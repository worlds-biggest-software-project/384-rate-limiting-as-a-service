# Rate Limiting as a Service — Phased Development Plan

> Project: 384-rate-limiting-as-a-service · Created: 2026-05-30
> Purpose: Provide sufficient detail for Claude Code (Opus) to implement each phase end-to-end.

This plan synthesises `research.md`, `features.md`, `standards.md`, `README.md`, and `data-model-suggestion-1.md` (Entity-Centric Normalized Relational) into a concrete, phased implementation specification for an open, AI-native rate-limiting platform.

The product is a **data-plane evaluation service** (synchronous `check` API on the request hot path, backed by Redis) plus a **control-plane REST API** (policy/plan/consumer CRUD in Postgres), plus a usage/analytics layer, AI-native metering and anomaly detection, and a set of edge/middleware SDKs.

---

## Core Requirements (synthesised)

- **What it does**: Gateways and SDKs call a synchronous `POST /v1/check` before processing a request. The data plane resolves the applicable policy (algorithm + limit + dimension), atomically updates a Redis counter via a Lua script, and returns allow/deny plus RFC-6585 / IETF-draft rate-limit headers. The control plane manages policies, plans, consumers, namespaces, and overrides without redeploying the data plane (hot reload). The platform meters not just request counts but LLM tokens and compute cost, and flags anomalous usage.
- **Users**: platform/infrastructure engineers at API-first companies, B2B SaaS vendors enforcing plan tiers, AI product teams metering agent traffic.
- **Differentiators**: AI-native token/cost metering (not request counts); hierarchical (user-within-organisation) quotas; configurable fail-open/fail-closed; IETF-draft header support with legacy shims; anomaly detection and predictive exhaustion; pure rate-limiting microservice (not a heavyweight gateway).
- **Deployment**: self-hosted (Docker / Kubernetes); data plane horizontally scalable and stateless (state in Redis); control plane backed by Postgres. Optional edge enforcement via Cloudflare Worker / Vercel Edge SDK.
- **Standards**: RFC 6585 (429), RFC 9110 (`Retry-After`), IETF draft `RateLimit`/`RateLimit-Policy` headers, OpenAPI 3.1 for the management API, OWASP API4:2023, Envoy RLS proto (later phase), Redis RESP/Lua for atomic counters.

---

## Technology Decisions

| Concern | Choice | Rationale |
|---------|--------|-----------|
| Primary language (data plane) | **Go 1.23** | The data plane is latency-critical (sub-10 ms p99 target on every request). Go gives predictable GC, native concurrency, a fast HTTP/gRPC stack, and small static binaries ideal for Kubernetes sidecars and the Envoy RLS service. This matches Tyk and the Envoy reference RLS, both Go. |
| Control-plane language | **Go 1.23** (same binary family) | Keeping one language avoids a polyglot build/test toolchain. The control plane is not latency-sensitive but shares the Redis/Postgres clients, config types, and Lua-script registry with the data plane. A build flag/sub-command selects `dataplane` vs `controlplane` role. |
| Data-plane HTTP framework | **chi** (`go-chi/chi/v5`) | Minimal, idiomatic `net/http` router with middleware; no reflection on the hot path. Lower overhead than gin for the check endpoint. |
| Control-plane API style | **chi + OpenAPI 3.1** generated via `oapi-codegen` (spec-first) | The management API must be OpenAPI-described (standards.md). Spec-first with `oapi-codegen` generates server stubs and typed models from `openapi.yaml`, guaranteeing the spec and code never drift. |
| Counter store | **Redis 7.4** (cluster or sentinel) via `redis/go-redis/v9` | Dominant distributed rate-limit backend (standards.md). Lua `EVALSHA` gives atomic, race-free counter ops. Cluster/sentinel support matches the multi-region requirement. |
| Lua scripts | Hand-written, registered via `SCRIPT LOAD` | One script per algorithm (fixed window, sliding window log, token bucket, leaky bucket, concurrent). Atomicity guarantees correctness under concurrency; `EVALSHA` avoids re-sending script bodies. |
| Config store / control plane DB | **PostgreSQL 16** via `jackc/pgx/v5` | The normalized model (data-model-suggestion-1) needs referential integrity, partitioned tables (`usage_log`, `audit_log`), JSONB (`metadata`, `diff`), and `INET`/array types — all native to Postgres. |
| Migrations | **golang-migrate** | Versioned, reversible SQL migrations; integrates with CI and `docker-compose`. |
| Config hot reload | **Postgres `LISTEN/NOTIFY` + in-memory policy cache** | Control-plane writes emit `NOTIFY policy_changed`; data-plane instances subscribe and refresh their cache. Achieves hot reload without restart (README requirement) without adding etcd (avoids APISIX's operational burden). |
| Background jobs / async | **River** (`riverqueue/river`, Postgres-backed queue) | Webhook delivery, alert evaluation, usage rollups, and anomaly scans are async. River reuses the existing Postgres connection pool — no extra broker (Redis is reserved for the latency-critical counter path). |
| Metrics | **Prometheus** via `prometheus/client_golang` | `/metrics` endpoint exposing 429 rate, check latency histogram, Redis errors, fail-open events (README + features.md). |
| LLM provider (AI features) | **Anthropic Claude** via REST, behind a provider interface | Natural-language policy authoring and anomaly summarisation. Wrapped in a `LLMProvider` interface so the model is swappable; prompts use caching. |
| Anomaly detection | **In-process statistics (EWMA + z-score)**, optional LLM summarisation | Baseline deviation detection needs no heavyweight ML; EWMA over per-consumer windows is cheap and explainable. LLM only summarises/explains flagged anomalies. |
| Frontend (dashboard + portal) | **Next.js 15 (App Router) + TypeScript + shadcn/ui + Tailwind** | Operator dashboard and embeddable self-serve customer portal. Server Components fetch from the control-plane REST API. Separate deployable from the Go services. |
| SDKs | **TypeScript** (`@rlaas/sdk`, `@rlaas/next`, `@rlaas/hono`) | README targets Next.js/Hono/Remix/Astro and edge runtimes; TS covers all of them. SDK calls the `check` API over HTTP (REST, no persistent TCP) for edge compatibility. |
| Service-mesh integration | **gRPC implementing Envoy RLS v3 proto** | standards.md identifies Envoy RLS as the de facto mesh interface; expose the same Redis-backed engine over the RLS gRPC contract. |
| Testing (Go) | **`testing` + testify + `miniredis` + `dockertest`/testcontainers** | `miniredis` for fast unit tests of Lua-equivalent logic; testcontainers for real Redis/Postgres integration tests. |
| Testing (TS) | **Vitest + Playwright** | Vitest for SDK/unit; Playwright for dashboard/portal e2e. |
| Lint / format | **golangci-lint + gofumpt** (Go); **ESLint + Prettier + tsc** (TS) | Standard, CI-enforced. |
| Containerisation | **Docker (multi-stage) + docker-compose + Helm chart** | Self-hosted deployment with Kubernetes-native integration (README). |
| Auth (management API) | **API keys (hashed, prefixed) + optional OIDC** | Matches `users.api_key_hash`/`oidc_subject` in the data model and OAuth 2.0 standards alignment. |

### Project Structure

```
rate-limiting-as-a-service/
├── go.mod
├── go.sum
├── Dockerfile                      # multi-stage; builds the single `rlaas` binary
├── docker-compose.yml              # postgres + redis + dataplane + controlplane + dashboard
├── Makefile                        # build, test, lint, migrate, gen
├── openapi/
│   └── openapi.yaml                # OpenAPI 3.1 spec (source of truth for control plane)
├── proto/
│   └── envoy_rls/                  # vendored Envoy RLS v3 proto + generated stubs
├── migrations/                     # golang-migrate SQL files (NNNN_name.up.sql / .down.sql)
├── cmd/
│   └── rlaas/
│       └── main.go                 # role selector: `rlaas dataplane` | `rlaas controlplane` | `rlaas worker` | `rlaas migrate`
├── internal/
│   ├── config/                     # env + file config loading, validation
│   ├── model/                      # shared domain types (Policy, Plan, Consumer, Decision, ...)
│   ├── store/
│   │   ├── postgres/               # pgx repositories per entity
│   │   └── redis/                  # connection mgmt, script registry
│   ├── engine/                     # algorithm dispatch, decision logic, fail-open/closed
│   │   └── scripts/                # *.lua (fixed_window, sliding_window, token_bucket, leaky_bucket, concurrent)
│   ├── resolver/                   # policy/override/plan resolution + in-memory cache + LISTEN/NOTIFY
│   ├── headers/                    # IETF-draft + legacy X-RateLimit header builders
│   ├── dataplane/                  # chi handlers: POST /v1/check, /v1/batch-check, /metrics, /healthz
│   ├── controlplane/              # generated + hand-written CRUD handlers
│   │   ├── auth/                    # API key + OIDC middleware, scopes
│   │   └── handlers/
│   ├── usage/                      # usage_log writer (async), rollups, dashboards queries
│   ├── alerts/                     # threshold + predictive alert evaluation
│   ├── anomaly/                    # EWMA/z-score detector
│   ├── ai/                         # LLMProvider interface, NL-policy parser, anomaly summariser
│   ├── webhook/                    # signed webhook delivery (River jobs)
│   ├── grpc/                       # Envoy RLS v3 server
│   ├── metrics/                    # prometheus collectors
│   └── worker/                     # River job definitions + runner
├── sdks/
│   └── typescript/
│       ├── core/                   # @rlaas/sdk (framework-agnostic check client)
│       ├── next/                   # @rlaas/next middleware
│       └── hono/                   # @rlaas/hono middleware
├── web/                            # Next.js dashboard + embeddable portal
│   ├── app/
│   ├── components/
│   └── lib/
├── deploy/
│   └── helm/                       # Helm chart
└── test/
    ├── fixtures/                   # sample policies, plans, OpenAPI request bodies
    └── e2e/                        # cross-service e2e scripts
```

---

## Phase 1: Foundation — Project Scaffold, Config, Data Model

### Purpose
Establish the buildable skeleton: the single multi-role binary, configuration loading, the Postgres schema (from data-model-suggestion-1), migrations, and the shared domain model types. After this phase the services start, connect to Redis and Postgres, run migrations, and expose health checks — but enforce nothing yet. Everything else builds on these foundations without restructuring.

### Tasks

#### 1.1 — Repository scaffold and multi-role binary

**What**: Create the Go module, `cmd/rlaas/main.go` role selector, Makefile, Dockerfile, and docker-compose.

**Design**:
- `main.go` dispatches on `os.Args[1]`: `dataplane`, `controlplane`, `worker`, `migrate`. Unknown role → usage message, exit 2.
- Each role is a function `func runDataplane(ctx, cfg) error` etc. (stubs returning after starting an HTTP listener that serves only `/healthz` for now).
- Graceful shutdown via `signal.NotifyContext(SIGINT, SIGTERM)`; HTTP servers use `srv.Shutdown(ctx)` with a 15 s timeout.
- `docker-compose.yml` services: `postgres:16`, `redis:7.4`, `migrate` (runs once), `dataplane` (port 8080), `controlplane` (port 8081), `worker`.

```go
type Role string
const (
    RoleDataplane    Role = "dataplane"
    RoleControlplane Role = "controlplane"
    RoleWorker       Role = "worker"
    RoleMigrate      Role = "migrate"
)
```

**Testing**:
- `Unit: parse args "dataplane" → Role == RoleDataplane`.
- `Unit: parse args "bogus" → error, exit code 2`.
- `Integration: docker-compose up → /healthz on 8080 and 8081 both return 200`.

#### 1.2 — Configuration loading and validation

**What**: A `config` package that loads env vars (12-factor) with file override, validates, and applies defaults.

**Design**:
```go
type Config struct {
    Role            Role
    HTTPAddr        string        // default ":8080" (dataplane) / ":8081" (controlplane)
    PostgresURL     string        // required for controlplane/worker/migrate
    RedisURL        string        // required for dataplane
    RedisMode       string        // "single" | "cluster" | "sentinel" (default "single")
    FailoverMode    string        // "fail_open" | "fail_closed" (default "fail_open"); tenant value overrides
    CacheTTL        time.Duration // policy cache refresh fallback, default 30s
    UsageSampleRate float64       // 0..1, fraction of allowed checks logged (default 1.0)
    LLMAPIKey       string        // optional
    LLMModel        string        // default "claude-sonnet-4-6"
    LogLevel        string        // default "info"
}
func Load() (*Config, error) // reads env, validates, returns typed config
```
- Validation: `PostgresURL` required when role != dataplane; `RedisURL` required when role == dataplane; `FailoverMode` and `RedisMode` must be in their enums; `UsageSampleRate` in `[0,1]`.

**Testing**:
- `Unit: all required env set → Config with defaults filled`.
- `Unit: missing RedisURL with role=dataplane → error naming REDIS_URL`.
- `Unit: FailoverMode="fail_sideways" → ValidationError mentioning failover_mode`.
- `Unit: UsageSampleRate=1.5 → error`.

#### 1.3 — Database schema and migrations

**What**: Implement the 12-table normalized schema from data-model-suggestion-1 as golang-migrate files, including partitioning for `usage_log` and `audit_log`.

**Design**:
- One migration file per logical group: `0001_tenants_users`, `0002_namespaces_policies`, `0003_plans_plan_limits`, `0004_consumers_overrides`, `0005_usage_log_partitioned`, `0006_alerts`, `0007_ai_suggestions_audit`, `0008_notify_triggers`.
- Use the exact DDL from `data-model-suggestion-1.md` (tenants, users, namespaces, policies, plans, plan_limits, consumers, override_rules, usage_log, alerts, ai_suggestions, audit_log) including all CHECK constraints and indexes.
- `usage_log` and `audit_log` are `PARTITION BY RANGE`; create monthly partitions for the current and next month, plus a `pg_partman`-style helper SQL function `create_monthly_partition(table_name, month)`.
- Migration `0008` adds triggers: `AFTER INSERT OR UPDATE OR DELETE ON policies/plans/plan_limits/override_rules/consumers` → `pg_notify('config_changed', json_build_object('table', TG_TABLE_NAME, 'tenant_id', NEW.tenant_id)::text)`.

**Testing**:
- `Integration (real Postgres via testcontainers): run all up migrations → all 12 tables exist; run all down → schema empty`.
- `Integration: insert consumer referencing non-existent plan_id → FK violation`.
- `Integration: insert policy with algorithm='quantum' → CHECK violation`.
- `Integration: insert into usage_log for current month → lands in correct partition (verify via pg_partitions)`.
- `Integration: UPDATE a policy → a NOTIFY on channel config_changed is received by a LISTENing connection`.

#### 1.4 — Shared domain model and repository interfaces

**What**: Go structs mirroring the schema and repository interfaces (Postgres implementations land in later phases per entity, but interfaces are defined now).

**Design**:
```go
type Algorithm string // "fixed_window" | "sliding_window" | "token_bucket" | "leaky_bucket" | "concurrent"
type Dimension string // "api_key" | "ip" | "consumer" | "endpoint" | "service" | "user" | "organization" | "custom"

type Policy struct {
    ID, TenantID, NamespaceID uuid.UUID
    Name        string
    Algorithm   Algorithm
    Dimension   Dimension
    CustomDimensionKey *string
    LimitValue  int64
    WindowSeconds int
    BurstLimit  *int64
    TokensPerRequest int
    CostPerRequestCents *int
    RefillRate  *float64
    RefillIntervalMs *int
    MaxConcurrent *int
    ResponseCode int
    RetryAfterMode string // "dynamic" | "fixed" | "none"
    RetryAfterSeconds *int
    Priority    int
    IsActive    bool
}

type Consumer struct {
    ID, TenantID uuid.UUID
    ExternalID   string
    PlanID       *uuid.UUID
    OrganizationID *uuid.UUID
    AuthType     string
    APIKeyPrefix *string
    IsActive, IsBypass bool
    Metadata     map[string]any
}

type Decision struct {
    Allowed     bool
    LimitValue  int64
    Remaining   int64
    ResetSeconds int   // seconds until window/bucket reset
    RetryAfter  int    // seconds; 0 if allowed
    TokensConsumed int
    PolicyID    uuid.UUID
    FailedOpen  bool   // true if Redis was unavailable and we allowed by policy
}

type PolicyRepo interface {
    GetActiveByTenant(ctx context.Context, tenantID uuid.UUID) ([]Policy, error)
    Get(ctx, id uuid.UUID) (Policy, error)
    Create(ctx, Policy) (Policy, error)
    Update(ctx, Policy) (Policy, error)
    Delete(ctx, id uuid.UUID) error
}
// analogous: ConsumerRepo, PlanRepo, NamespaceRepo, OverrideRepo, TenantRepo, UserRepo, UsageRepo, AlertRepo, AISuggestionRepo, AuditRepo
```

**Testing**:
- `Unit: JSON round-trip of Decision preserves all fields`.
- `Unit: Policy with Algorithm="token_bucket" but nil RefillRate → validation error from Policy.Validate()`.
- (Repository implementations tested in their respective phases.)

---

## Phase 2: Core Rate-Limiting Engine (Redis + Lua Algorithms)

### Purpose
Implement the heart of the product: atomic, distributed counters in Redis for each algorithm, exposed through a single `Engine.Evaluate(policy, key, tokens) → Decision`. This is pure library code with no HTTP surface yet, fully unit-testable against `miniredis` and real Redis. After this phase the platform can make correct allow/deny decisions for any algorithm given a policy and key.

### Tasks

#### 2.1 — Redis connection management and script registry

**What**: A `redis` package that opens single/cluster/sentinel clients and loads all Lua scripts, caching their SHAs.

**Design**:
```go
type Store struct {
    client  redis.UniversalClient
    shas    map[Algorithm]string // EVALSHA hashes
}
func NewStore(cfg *config.Config) (*Store, error) // dial per RedisMode, ping, SCRIPT LOAD all algorithms
func (s *Store) eval(ctx, alg Algorithm, keys []string, args ...any) ([]any, error)
// eval uses EVALSHA; on NOSCRIPT error, reloads the script and retries once.
```
- Scripts embedded via `//go:embed scripts/*.lua`.

**Testing**:
- `Integration (miniredis): NewStore loads all 5 scripts; shas map has 5 entries`.
- `Integration (real Redis): EVALSHA after FLUSHALL+SCRIPT FLUSH → NOSCRIPT triggers reload+retry, succeeds`.

#### 2.2 — Lua algorithm scripts

**What**: One atomic Lua script per algorithm returning `{allowed, remaining, reset_ms, retry_after_ms}`.

**Design** (script contracts; `KEYS[1]` = counter key, `ARGV` = parameters):

- **fixed_window.lua** — `ARGV: limit, window_ms, tokens`. `INCRBY` key by tokens; if first increment, `PEXPIRE window_ms`. Allowed if value ≤ limit. `reset_ms` = remaining TTL.
- **sliding_window.lua** — log variant using a sorted set. `ARGV: limit, window_ms, tokens, now_ms, member`. `ZREMRANGEBYSCORE key 0 (now-window)`; `ZCARD`; if count+tokens ≤ limit, `ZADD now_ms member` (tokens entries) and allow; `PEXPIRE window_ms`. `reset_ms` = oldest entry + window − now.
- **token_bucket.lua** — `ARGV: capacity(burst), refill_rate_per_sec, tokens, now_ms`. Stored hash `{tokens_float, last_refill_ms}`. Refill = elapsed × rate, cap at capacity; if tokens ≥ requested, deduct and allow. `retry_after_ms` = `(requested − tokens)/rate × 1000`.
- **leaky_bucket.lua** — `ARGV: capacity, leak_rate_per_sec, tokens, now_ms`. Same hash shape; leak elapsed×rate from the queue; if queue+tokens ≤ capacity, add and allow.
- **concurrent.lua** — `ARGV: max_concurrent, lease_ttl_ms, op, lease_id`. `op=acquire`: `ZREMRANGEBYSCORE` expired leases, `ZCARD`, if < max `ZADD now+ttl lease_id` allow; `op=release`: `ZREM lease_id`.

All scripts are deterministic, take time from `ARGV` (not Redis `TIME`) so behaviour is testable and repl-safe. Return type is a Lua array of 4 integers.

**Testing** (each algorithm, against real Redis):
- `fixed_window: 10 requests limit=10 → all allowed; 11th → denied, retry_after = TTL`.
- `fixed_window: boundary — 10 at end of window + 10 at start of next → all 20 allowed (documented burst behaviour)`.
- `sliding_window: 10 spread over window, limit=10 → 11th denied; after oldest expires, 1 allowed`.
- `token_bucket: capacity=10 refill=1/s → 10 burst allowed, 11th denied; after 2s, exactly 2 allowed`.
- `token_bucket: tokens=5 per request, capacity=10 → 2 allowed, 3rd denied`.
- `leaky_bucket: capacity=5 leak=1/s → 5 queued; 6th denied; after 1s, 1 admitted`.
- `concurrent: max=3 → 3 acquires allowed, 4th denied; release one → next acquire allowed; expired lease auto-reclaimed`.
- `Concurrency: 100 goroutines incrementing fixed_window limit=50 → exactly 50 allowed (atomicity)`.

#### 2.3 — Engine dispatch and Decision construction

**What**: `Engine.Evaluate` selects the script by `policy.Algorithm`, builds the Redis key, calls `eval`, and maps the Lua result to a `Decision`, applying `RetryAfterMode`.

**Design**:
```go
func (e *Engine) Evaluate(ctx context.Context, p model.Policy, key string, tokens int) (model.Decision, error)
// key = fmt.Sprintf("rl:{%s}:%s:%s", p.TenantID, p.ID, dimensionValue)  // hash tag {tenant} keeps key on one cluster slot
```
- `RetryAfterMode`: `dynamic` → from script's `retry_after_ms`; `fixed` → `policy.RetryAfterSeconds`; `none` → 0.
- Fail-open/closed handled by the caller (Phase 3), but `Evaluate` returns the raw Redis error so the caller can decide.

**Testing**:
- `Unit (miniredis): Evaluate with token_bucket policy → Decision.Remaining and RetryAfter populated correctly`.
- `Unit: RetryAfterMode="fixed", RetryAfterSeconds=30, denied → Decision.RetryAfter == 30`.
- `Unit: Redis down → Evaluate returns error (no Decision masking)`.

---

## Phase 3: Data-Plane Check API + Header Generation + Graceful Degradation

### Purpose
Expose the engine over the synchronous HTTP `check` API that gateways/SDKs call, with policy resolution, standards-compliant headers, fail-open/closed behaviour, and Prometheus metrics. After this phase the platform delivers its core value: a running data plane that enforces a policy on real traffic and returns correct 429s and headers — even though policies are still loaded directly (full control-plane CRUD arrives in Phase 4, resolver caching here uses a simple bootstrap loader).

### Tasks

#### 3.1 — Policy/override resolution with in-memory cache and hot reload

**What**: A `resolver` that, given a check request, returns the effective policy (base policy + plan limit + override), cached in memory and refreshed via Postgres `LISTEN config_changed`.

**Design**:
```go
type Resolver struct { cache atomic.Pointer[tenantSnapshot]; ... }
type tenantSnapshot struct {
    policies  map[uuid.UUID]model.Policy
    consumers map[string]model.Consumer // keyed by external_id
    planLimits map[planPolicyKey]model.PlanLimit
    overrides map[overrideKey]model.OverrideRule
}
func (r *Resolver) Resolve(req CheckRequest) (effective model.Policy, c model.Consumer, bypass bool, err error)
```
Resolution order (highest priority wins): active **override_rule** for (consumer, policy) → **plan_limit** for consumer's plan → base **policy**. If `consumer.IsBypass` or an override of type `bypass` → `bypass=true`. Snapshot rebuilt on `NOTIFY` (debounced 200 ms) and on `CacheTTL` fallback timer.

**Testing**:
- `Unit: consumer with plan_limit overrides base policy limit`.
- `Unit: active override_rule (custom_limit) beats plan_limit`.
- `Unit: expired override (expires_at in past) is ignored`.
- `Unit: is_bypass consumer → bypass=true`.
- `Integration: UPDATE policy in Postgres → resolver snapshot reflects new limit within 300 ms`.

#### 3.2 — `POST /v1/check` endpoint

**What**: The hot-path endpoint gateways call before processing a request.

**Design**:
```
POST /v1/check
Authorization: Bearer <gateway-api-key>
{
  "tenant": "acme",                 // slug
  "policy": "api-requests",         // policy name, optional if namespace+endpoint resolves
  "namespace": "chat",              // optional
  "endpoint": "/v1/chat",           // optional, for endpoint dimension
  "identifier": "consumer_abc",     // dimension value (api key id, ip, consumer external_id…)
  "tokens": 1                       // tokens/cost units to consume (default 1)
}
→ 200 {
  "allowed": true,
  "limit": 1000, "remaining": 994, "reset": 42, "retry_after": 0,
  "policy_id": "…", "failed_open": false
}
```
- Response headers (built by Phase 3.3) are set on the gateway's behalf and echoed: `RateLimit`, `RateLimit-Policy`, and/or `X-RateLimit-*`, plus `Retry-After` when denied.
- On deny, the body still returns 200 to the gateway (the gateway decides to emit 429 to its client); a `?mode=proxy` variant returns the configured `response_code` directly for transparent-proxy use.
- A successful resolve+evaluate must complete with p99 < 10 ms (excluding network).

**Testing**:
- `Integration (mocked resolver + real Redis): allowed request → 200, allowed=true, remaining decremented`.
- `Integration: request over limit → allowed=false, retry_after > 0`.
- `Integration: tokens=100 against token_bucket capacity=50 → allowed=false`.
- `Integration: unknown tenant slug → 404`.
- `Integration: missing Authorization → 401`.
- `Integration: bypass consumer → allowed=true, no Redis call (verify via miniredis call count)`.

#### 3.3 — Rate-limit header builder (IETF draft + legacy)

**What**: Build response headers per the tenant's `header_format`.

**Design**:
```go
func BuildHeaders(format string, d model.Decision, windowSeconds int) http.Header
// "ietf_draft": RateLimit: "limit=1000, remaining=994, reset=42"  (structured field)
//               RateLimit-Policy: "1000;w=60"
// "legacy_x_ratelimit": X-RateLimit-Limit, X-RateLimit-Remaining, X-RateLimit-Reset (epoch)
// "both": emit both sets
// Always set Retry-After (delta-seconds) when !allowed, per RFC 9110.
```

**Testing**:
- `Unit: ietf_draft, allowed → RateLimit and RateLimit-Policy present, no Retry-After`.
- `Unit: legacy, denied → X-RateLimit-Remaining=0, Retry-After=<n>`.
- `Unit: both → all five headers present`.
- `Unit: X-RateLimit-Reset is a future unix epoch consistent with reset seconds`.

#### 3.4 — Graceful degradation (fail-open / fail-closed)

**What**: Wrap `Engine.Evaluate` so Redis unavailability resolves per the tenant's `failover_mode`.

**Design**:
- On Redis error/timeout (configurable `RedisTimeout`, default 50 ms), if `failover_mode=fail_open` → `Decision{Allowed:true, FailedOpen:true}`; if `fail_closed` → `Decision{Allowed:false}` with `response_code`.
- Increment `rlaas_fail_open_total` / `rlaas_fail_closed_total` metrics; log at WARN.

**Testing**:
- `Integration: stop Redis, fail_open tenant → check returns allowed=true, failed_open=true, metric incremented`.
- `Integration: stop Redis, fail_closed tenant → allowed=false`.
- `Integration: Redis slow > timeout → treated as failure path`.

#### 3.5 — Prometheus metrics + health endpoints

**What**: `/metrics`, `/healthz` (liveness), `/readyz` (Redis ping).

**Design**: Collectors — `rlaas_check_duration_seconds` (histogram, labels: algorithm, allowed), `rlaas_checks_total` (counter, labels: tenant, allowed), `rlaas_429_total`, `rlaas_redis_errors_total`, `rlaas_fail_open_total`. `/readyz` returns 503 if Redis ping fails.

**Testing**:
- `Integration: after N checks, /metrics exposes rlaas_checks_total == N`.
- `Integration: Redis down → /readyz returns 503, /healthz returns 200`.

---

## Phase 4: Control-Plane Management API (OpenAPI 3.1 CRUD)

### Purpose
Provide the REST control plane so operators create and update tenants, namespaces, policies, plans, plan-limits, consumers, and overrides without redeploying the data plane (hot reload already wired in Phase 3.1 via NOTIFY). This is the operator-facing surface and the contract the dashboard and SDKs depend on. Specified spec-first in OpenAPI 3.1.

### Tasks

#### 4.1 — OpenAPI 3.1 spec and code generation

**What**: Author `openapi/openapi.yaml` describing all management resources and generate typed server stubs/models with `oapi-codegen`.

**Design**:
- Resources (REST, JSON): `/v1/tenants`, `/v1/namespaces`, `/v1/policies`, `/v1/plans`, `/v1/plans/{id}/limits`, `/v1/consumers`, `/v1/overrides`, `/v1/usage`, `/v1/alerts`.
- Each list endpoint supports `?limit&cursor` (keyset pagination) and returns `{ data: [...], next_cursor }`.
- Document 429 responses and `RateLimit*` headers on every endpoint (the management API rate-limits itself — dogfooding). Use `x-rateLimit` extension (per standards.md OpenAPI-gap note) to annotate.
- Components: schemas mirror Phase 1.4 model types; `Error` schema `{ code, message, field? }`.

**Testing**:
- `Unit: openapi.yaml validates against OpenAPI 3.1 meta-schema (spectral lint, zero errors)`.
- `Build: oapi-codegen produces server interface + models; package compiles`.

#### 4.2 — Postgres repositories (pgx)

**What**: Implement all `*Repo` interfaces from Phase 1.4 against Postgres.

**Design**: One file per entity in `internal/store/postgres`. Use prepared statements; tenant-scope every query by `tenant_id` (defence-in-depth multi-tenancy). `Create` returns the row with DB-generated `id`/timestamps. Keyset pagination via `WHERE (created_at, id) < ($cursor)`.

**Testing**:
- `Integration (testcontainers Postgres): Create→Get→Update→Delete round-trip for each entity`.
- `Integration: list with cursor returns stable, non-overlapping pages`.
- `Integration: cross-tenant Get (wrong tenant_id) → not found`.

#### 4.3 — Auth middleware (API key + OIDC) and scopes

**What**: Authenticate management requests via hashed API key or OIDC bearer; enforce role/scope.

**Design**:
- API key format `rlk_<prefix>_<secret>`; store `api_key_hash` (argon2id) + `api_key_prefix`. Lookup by prefix, verify hash.
- OIDC: validate JWT signature against tenant's configured issuer JWKS, map `oidc_subject` → user.
- Roles from `users.role`: `owner|admin|operator|viewer|service_account`. Middleware checks required scope per route (e.g., `POST /policies` needs `operator`+).

**Testing**:
- `Integration: valid API key → request proceeds with user context`.
- `Integration: viewer role POST /policies → 403`.
- `Integration: tampered JWT → 401`.
- `Integration: revoked/inactive user → 401`.

#### 4.4 — CRUD handlers + validation + audit logging

**What**: Wire generated stubs to repositories with request validation and `audit_log` writes.

**Design**:
- Validate against model `Validate()` (e.g., token_bucket requires refill_rate; sliding_window requires window_seconds).
- Every mutating call writes an `audit_log` row `{actor_id, actor_type, action, entity_type, entity_id, diff}` where `diff` is a JSON patch of before/after.
- Mutations rely on Phase 1.3 NOTIFY triggers for cache invalidation (no extra publish needed).

**Testing**:
- `Integration: create token_bucket policy without refill_rate → 422 with field="refill_rate"`.
- `Integration: update policy → audit_log row written with correct diff`.
- `Integration: create policy → data-plane resolver picks up new policy (cross-service e2e)`.
- `Integration: enforce tenant max_policies → 409 when exceeded`.

---

## Phase 5: AI-Native Metering (Tokens & Cost)

### Purpose
Deliver the headline differentiator: limits expressed in LLM tokens and monetary cost rather than request counts. Builds directly on the engine (token_bucket/fixed_window already accept a `tokens` argument) and the control plane (policies carry `tokens_per_request`, `cost_per_request_cents`, plan_limits carry `monthly_token_quota`, `monthly_cost_cap_cents`). After this phase a single `check` can debit N tokens and a separate monthly cost cap can block a consumer who exceeds their spend.

### Tasks

#### 5.1 — Token-cost check semantics

**What**: Let `check` requests declare token/cost consumption and enforce token-denominated policies.

**Design**:
- `CheckRequest.tokens` is the unit count debited (already plumbed). For token policies, `limit_value` is tokens-per-window; the same Lua scripts apply with `tokens=N`.
- New optional `cost_cents` field on `CheckRequest`; when a policy has `cost_per_request_cents` or a plan_limit has `monthly_cost_cap_cents`, the engine debits a second counter keyed `rl:{tenant}:cost:{consumer}:{yyyymm}` (fixed_window, window = month) using the cost amount.
- A single check may consult two counters (rate + monthly cost cap); deny if either is exhausted; report the binding limit in the response.

**Testing**:
- `Integration: token policy limit=100000/min, tokens=5000 → 20 allowed, 21st denied`.
- `Integration: monthly_cost_cap=$50, cost_cents accumulating → blocked at $50`.
- `Integration: rate ok but cost cap exhausted → denied with reason="cost_cap"`.

#### 5.2 — Provider metering hooks + usage attribution

**What**: Accept post-hoc actual usage (real token counts known only after an LLM response) to reconcile the optimistic debit.

**Design**:
```
POST /v1/reconcile
{ "tenant","consumer","policy","check_id","actual_tokens","actual_cost_cents" }
```
- The original `check` returns a `check_id`; `reconcile` adjusts the Redis counter by `(actual − estimated)` and writes the corrected `usage_log` row. Negative adjustments are clamped at zero.
- Optional pull integration: a `MeteringProvider` interface with an OpenAI/Anthropic adapter that maps model+usage → cost_cents (pricing table in config).

**Testing**:
- `Unit: estimated 1000 tokens, actual 1500 → counter increased by 500`.
- `Unit: estimated 1000, actual 800 → counter decreased by 200, not below 0`.
- `Integration: reconcile writes corrected usage_log row with actual_tokens`.

---

## Phase 6: Usage Logging, Analytics & Quota Dashboards

### Purpose
Persist enforcement decisions for analytics and power the per-consumer / per-plan usage views. Writing must not slow the hot path, so logging is asynchronous and sampled. After this phase the control plane can answer "what is consumer X's usage against quota?" and feed the dashboard.

### Tasks

#### 6.1 — Asynchronous usage logging

**What**: Buffer `usage_log` writes off the check hot path.

**Design**:
- Data plane pushes a `UsageEvent` to an in-memory buffered channel; a background flusher batches inserts (COPY) into the partitioned `usage_log` every 1 s or 500 events.
- Sampling: log all denied requests; log allowed requests at `UsageSampleRate`.
- On buffer-full, drop allowed-sampled events first (never drop denials) and increment `rlaas_usage_dropped_total`.

**Testing**:
- `Integration: 1000 checks → usage_log rows ≈ denials + sampled allows; all denials present`.
- `Unit: buffer full → allowed events dropped, denied retained, metric incremented`.
- `Bench: usage logging adds < 0.2 ms p99 to check (channel send only)`.

#### 6.2 — Usage rollups and quota query API

**What**: Aggregate usage and expose `GET /v1/usage` for dashboards.

**Design**:
- River job rolls up `usage_log` into `usage_rollup` (hourly/daily per consumer/policy) — add a migration `0009_usage_rollup`.
- `GET /v1/consumers/{id}/usage?period=day&from=&to=` → series of `{ bucket, allowed, denied, tokens, cost_cents, limit, pct_used }`.
- `GET /v1/plans/{id}/usage` → aggregate across consumers on the plan.

**Testing**:
- `Integration: seed usage_log, run rollup job → usage_rollup populated correctly`.
- `Integration: GET consumer usage → series matches seeded data; pct_used computed against plan_limit`.

#### 6.3 — Operator dashboard (Next.js)

**What**: Web dashboard for policies, consumers, plans, and real-time usage.

**Design**: Next.js App Router pages — Policies (CRUD forms), Consumers (list + per-consumer usage heatmap), Plans (tier editor + plan_limits matrix), Live (429-rate and latency charts from `/metrics` via a proxy + usage API). shadcn/ui components; Server Components fetch the control-plane API server-side with the operator session token.

**Testing**:
- `Playwright e2e: create policy via UI → appears in list and via API`.
- `Playwright e2e: consumer usage page renders chart from seeded data`.
- `Component: plan_limits matrix edits POST correct payload`.

---

## Phase 7: Alerts, Webhooks & Self-Serve Customer Portal

### Purpose
Notify operators and customers as quotas are approached or breached, and give end customers a self-serve view of their own consumption. Uses the async worker (River) and the `alerts` table.

### Tasks

#### 7.1 — Threshold alert evaluation

**What**: Generate `alerts` when consumers cross configurable usage thresholds.

**Design**:
- River cron job (every 60 s) compares current usage (Redis counters + monthly rollups) to plan limits; emits `alerts` rows of type `threshold_warning` (80%), `approaching_limit` (95%), `quota_exhausted` (100%), `cost_cap_warning`.
- Deduplicate: one alert per (consumer, policy, alert_type) per window; respect `acknowledged_at`.

**Testing**:
- `Integration: consumer at 85% → threshold_warning alert created once, not duplicated next tick`.
- `Integration: acknowledged alert → not regenerated until reset`.

#### 7.2 — Signed webhook delivery

**What**: Deliver alert events to the tenant's `webhook_url` with HMAC signatures.

**Design**:
- River job posts `{ event, alert, consumer, timestamp }` with header `X-RLaaS-Signature: sha256=<hmac(webhook_secret, body)>`.
- Retries with exponential backoff (max 5), then dead-letters; delivery status recorded.

**Testing**:
- `Integration (httptest server): alert → webhook POST with valid HMAC`.
- `Integration: receiver returns 500 → retried with backoff; after max → dead-lettered`.
- `Unit: signature verifies with the tenant secret`.

#### 7.3 — Embeddable self-serve customer portal

**What**: A scoped, embeddable view where a tenant's customer sees only their own usage against quota.

**Design**: Next.js route `/portal/[consumerToken]`; consumer-scoped read-only token (short-lived JWT signed by control plane) grants access to that consumer's usage API only. Shows consumption gauges, history, and current plan limits. No write access.

**Testing**:
- `Playwright e2e: valid consumer token → sees own usage only`.
- `Integration: token scoped to consumer A cannot fetch consumer B usage → 403`.
- `Integration: expired token → 401`.

---

## Phase 8: Anomaly Detection & AI Assistance

### Purpose
Deliver the AI-native intelligence layer: detect usage that deviates from a consumer's baseline before a breach, predict quota exhaustion, recommend limits, and support natural-language policy authoring. Persists outputs to `ai_suggestions` and `alerts`.

### Tasks

#### 8.1 — Baseline anomaly detection (EWMA + z-score)

**What**: Flag consumers whose traffic deviates sharply from their historical baseline.

**Design**:
- Per (consumer, policy) maintain an EWMA mean and variance over rollup buckets (stored in `usage_rollup` or a small state table). A bucket with z-score > configurable threshold (default 3.0) emits an `alerts` row `anomaly_detected` and an `ai_suggestions` row `anomaly_detection` with the computed score and contributing window.
- Runs as a River cron consuming new rollup buckets.

**Testing**:
- `Unit: steady traffic then 10x spike → z-score exceeds threshold, anomaly flagged`.
- `Unit: gradual organic growth → no false positive`.
- `Unit: cold start (< N buckets) → no detection`.

#### 8.2 — Predictive quota exhaustion + limit recommendation

**What**: Project current consumption to predict when a monthly quota will be exhausted; recommend a limit/plan.

**Design**:
- Linear/seasonal projection over the current period's rollups → `predictive_exhaustion` alert with ETA when projected to hit 100% before period end.
- `limit_recommendation` `ai_suggestions` computed from observed p99 usage × safety factor, surfaced in the dashboard for one-click accept (writes a policy/plan_limit update).

**Testing**:
- `Unit: linear growth reaching limit on day 20 of 30 → predictive_exhaustion with ETA day ~20`.
- `Unit: recommendation = p99 × 1.5, rounded → matches expected`.
- `Integration: accept suggestion → plan_limit updated, suggestion status=accepted`.

#### 8.3 — Natural-language policy authoring

**What**: Convert "allow 1,000 requests per minute for Pro, 100 for Free" into structured policy/plan_limit proposals.

**Design**:
- `POST /v1/ai/policy` `{ prompt }` → `LLMProvider` with a structured-output prompt returning JSON matching the policy/plan schema; validated against model `Validate()`; returned as a `natural_language_policy` `ai_suggestion` (pending) for human confirmation — never auto-applied.
- Prompt template includes the policy JSON schema and few-shot examples; uses prompt caching for the schema/system block.

**Testing**:
- `Unit (mocked LLM): prompt → parsed proposal with limit=1000, window_seconds=60, tier mapping`.
- `Unit: LLM returns invalid schema → 422, no suggestion persisted`.
- `Integration: confirm suggestion → policy + plan_limits created, audit logged`.

---

## Phase 9: Edge & Framework SDKs

### Purpose
Make adoption trivial from the runtimes the README targets. SDKs call the `check` API over HTTP (REST, edge-compatible — no persistent TCP) and translate the decision into framework responses with correct headers.

### Tasks

#### 9.1 — Core TypeScript SDK (`@rlaas/sdk`)

**What**: Framework-agnostic client.

**Design**:
```ts
const rl = new RateLimiter({ baseUrl, apiKey, failOpen: true, timeoutMs: 50 });
const res = await rl.check({ tenant, policy, identifier, tokens });
// res: { allowed, limit, remaining, reset, retryAfter, headers }
```
- Implements client-side fail-open on timeout (mirrors server `failover_mode`). Optional hot-invocation cache of recent decisions (Upstash-style) to reduce remote calls within one edge invocation.

**Testing**:
- `Vitest (msw mock): allowed → res.allowed true`.
- `Vitest: timeout + failOpen → allowed true`.
- `Vitest: builds correct headers object from response`.

#### 9.2 — Next.js middleware (`@rlaas/next`) and Hono (`@rlaas/hono`)

**What**: Drop-in middleware emitting 429 + headers automatically.

**Design**:
- `@rlaas/next`: `export const middleware = rateLimit({ ... })`; on deny returns `NextResponse` 429 with `Retry-After` and `RateLimit*` headers; identifier resolved from configurable extractor (IP, header, cookie).
- `@rlaas/hono`: `app.use(rateLimit({...}))`.

**Testing**:
- `Vitest: Next middleware on deny → 429 with Retry-After`.
- `Vitest: Hono middleware allowed → next() called, headers set`.
- `e2e: sample Next app under load → 429s appear after limit`.

---

## Phase 10: Service-Mesh Integration & Hardening

### Purpose
Expose the engine over the Envoy RLS gRPC contract for service-mesh users, and finalise production hardening: multi-region Redis, packaging, and performance validation. After this phase the platform is deployable in mesh and Kubernetes environments and meets its latency targets.

### Tasks

#### 10.1 — Envoy RLS v3 gRPC server

**What**: Implement the Envoy `RateLimitService.ShouldRateLimit` RPC backed by the same engine.

**Design**:
- Vendor the Envoy RLS v3 proto; map Envoy `domain` → tenant/namespace and `descriptors` → dimension/identifier; reply `OK`/`OVER_LIMIT`; return `RESOURCE_EXHAUSTED` semantics via the RLS response code.
- Reuse `Resolver` + `Engine`; gRPC server runs in the `dataplane` role on a separate port.

**Testing**:
- `Integration: ShouldRateLimit under limit → OK; over → OVER_LIMIT`.
- `Integration (Envoy in docker-compose): real Envoy filter delegates to the service, throttles correctly`.

#### 10.2 — Multi-region Redis & key hash-tagging

**What**: Document and enforce cluster-safe keys and optional per-region counters.

**Design**: All counter keys use the `{tenant}` hash tag (Phase 2.3) so a tenant's keys land on one slot. Config `RedisMode=cluster|sentinel` with per-region URLs; document the eventual-consistency over-limit window (standards.md AP/CP note).

**Testing**:
- `Integration (redis-cluster docker-compose): keys for one tenant on one slot; checks succeed across nodes`.

#### 10.3 — Packaging, Helm chart, and performance validation

**What**: Production deploy artefacts and a load test proving the latency target.

**Design**: Multi-stage Dockerfile; Helm chart with separate deployments for dataplane (HPA on CPU/QPS), controlplane, worker, plus Postgres/Redis dependencies as values. A `k6` load test script driving `/v1/check`.

**Testing**:
- `Load (k6): sustained 5k RPS → p99 check latency < 10 ms; error rate 0`.
- `Integration: helm template renders valid manifests (helm lint)`.
- `Integration: docker build succeeds; image runs all four roles`.

---

## Phase Summary & Dependencies

```
Phase 1: Foundation (scaffold, config, schema, model)   ─── required by everything
    │
Phase 2: Core Engine (Redis + Lua algorithms)           ─── requires Phase 1
    │
Phase 3: Data-Plane Check API + headers + degradation   ─── requires Phase 2  ◄── core value ships here
    │
Phase 4: Control-Plane Management API (OpenAPI CRUD)     ─── requires Phase 1, 3 (resolver)
    │
    ├── Phase 5: AI-Native Metering (tokens & cost)      ─── requires Phase 3, 4
    │
    ├── Phase 6: Usage Logging, Analytics & Dashboard    ─── requires Phase 3, 4 ── (6 can parallel 5)
    │       │
    │       └── Phase 7: Alerts, Webhooks, Portal        ─── requires Phase 6
    │       └── Phase 8: Anomaly Detection & AI           ─── requires Phase 6 ── (8 can parallel 7)
    │
    └── Phase 9: Edge & Framework SDKs                   ─── requires Phase 3 ── (9 can parallel 5–8)
              │
Phase 10: Service-Mesh Integration & Hardening          ─── requires Phase 3 (engine/resolver stable)
```

**Parallelism opportunities**
- Phases **5, 6, and 9** can all start once Phases 3 + 4 are complete (9 needs only Phase 3).
- Phases **7 and 8** can be developed concurrently once Phase 6 lands.
- Phase **10** (mesh + hardening) can begin as soon as the engine/resolver (Phases 2–3) are stable, in parallel with the analytics/AI track.

---

## Definition of Done (per phase)

Every phase is complete only when all of the following hold:

1. All tasks in the phase are implemented.
2. All unit and integration tests for the phase pass (`make test`).
3. `golangci-lint` + `gofumpt` pass for Go; `eslint` + `prettier` + `tsc --noEmit` pass for any TS/web changes.
4. `go vet` passes; no data races (`go test -race` clean for touched packages).
5. New DB changes ship as reversible `golang-migrate` files; `up` then `down` leaves a clean schema (verified in CI against a real Postgres).
6. New or changed control-plane endpoints appear in `openapi/openapi.yaml` and pass `spectral lint`; generated stubs are regenerated and committed.
7. New config options are documented (env var name + default) in the README/config reference.
8. `docker build` succeeds and the relevant role(s) boot under `docker-compose up`.
9. The phase's feature works end-to-end in `docker-compose` (cross-service where applicable, e.g. a control-plane write is reflected in the data plane).
10. New Prometheus metrics are registered and visible on `/metrics`.
11. For latency-sensitive changes (Phases 2, 3, 10), the relevant benchmark/load assertion still meets the sub-10 ms p99 check target.
```

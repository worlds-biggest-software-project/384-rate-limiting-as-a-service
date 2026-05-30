# Data Model Suggestion 2: Hybrid Relational + JSONB

> Project: Rate Limiting as a Service · Created: 2026-05-26

## Philosophy

This model consolidates the rate-limiting domain into fewer tables by embedding variable-structure data — plan limits, policy configurations, override rules, and consumer metadata — into JSONB columns on their parent entities. The relational backbone handles identity, high-volume usage logging, and the consumer lookup hot path, while JSONB handles the parts that vary by algorithm, dimension, and metering model.

This mirrors Upstash's approach where a rate limiter is configured as a single object with algorithm, limit, and window embedded together rather than normalised across tables. It also reflects how Cloudflare's Workers Rate Limiting binding exposes a single configuration object per binding rather than separate resources for policies and limits.

The hybrid approach is well-suited for rate limiting because policy configurations are inherently diverse (a token bucket needs refill rate, a sliding window needs window size, concurrent limits need max connections) and quota plans vary by the number and type of dimensions they cover. Embedding these in JSONB avoids a proliferation of algorithm-specific columns.

**Best for:** Rapid development of a rate-limiting platform where the policy evaluation path needs a single-document read and where plan/consumer configurations vary in structure across algorithms and metering models.

**Trade-offs:**
- (+) 6 tables instead of 12 — simpler schema, fewer migrations, faster development
- (+) Policy evaluation reads a single JSONB document — no JOINs for the hot path
- (+) Adding new algorithms or metering dimensions requires no schema migration
- (+) Consumer record is self-contained with quotas, overrides, and usage summary
- (-) No foreign-key enforcement between embedded plan limits and policies
- (-) Cross-consumer plan analytics require JSONB unpacking
- (-) Schema validation for policy configurations must happen at the application layer
- (-) Plan changes applied to many consumers require bulk JSONB updates

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| RFC 6585 (HTTP 429) | `policies.config_json.response_code` defaults to 429 |
| IETF Draft RateLimit Headers | `tenants.config_json.header_format` selects IETF draft or legacy headers |
| Envoy RLS Proto | `policies.config_json` maps to Envoy descriptor domain configuration |
| OWASP API4:2023 | Policies cover request rate, token consumption, and cost — full scope of resource consumption |
| OAuth 2.0 | `consumers.auth_json` supports API key, OAuth client credentials, and JWT claim authentication |
| JSON Schema 2020-12 | Policy `config_json` validated against published schemas per algorithm type |
| Redis RESP | Algorithm-specific config in JSONB maps directly to Redis Lua script parameters |

---

## Tables

### tenants

```sql
CREATE TABLE tenants (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            TEXT NOT NULL,
    slug            TEXT NOT NULL UNIQUE,
    plan            TEXT NOT NULL DEFAULT 'free' CHECK (plan IN ('free', 'pro', 'enterprise', 'self_hosted')),

    config_json     JSONB NOT NULL DEFAULT '{}'::jsonb,
    -- config_json example:
    -- {"redis_cluster_url": "redis://...", "redis_sentinel_url": null,
    --  "failover_mode": "fail_open", "header_format": "ietf_draft",
    --  "max_policies": 50, "max_consumers": 5000,
    --  "check_latency_target_ms": 10}

    users_json      JSONB NOT NULL DEFAULT '[]'::jsonb,
    -- users_json example:
    -- [{"id": "uuid", "email": "admin@co.com", "name": "Admin",
    --   "role": "admin", "oidc_subject": "google|123"},
    --  {"id": "uuid", "email": "gateway@co.com", "name": "Gateway SA",
    --   "role": "service_account", "api_key_prefix": "gw_",
    --   "scopes": ["check", "report"]}]

    plans_json      JSONB NOT NULL DEFAULT '[]'::jsonb,
    -- plans_json example:
    -- [{"id": "uuid", "name": "free", "display_name": "Free",
    --   "tier_order": 0, "is_default": true,
    --   "limits": [
    --     {"policy_name": "api_requests", "limit": 100, "window_seconds": 60,
    --      "tokens_per_request": 1},
    --     {"policy_name": "monthly_tokens", "limit": 10000, "window_seconds": 2592000,
    --      "tokens_per_request": 1}
    --   ]},
    --  {"id": "uuid", "name": "pro", "display_name": "Pro",
    --   "tier_order": 1, "monthly_cost_cents": 9900,
    --   "limits": [
    --     {"policy_name": "api_requests", "limit": 5000, "window_seconds": 60},
    --     {"policy_name": "monthly_tokens", "limit": 1000000, "window_seconds": 2592000},
    --     {"policy_name": "monthly_cost_cap", "limit": 50000, "window_seconds": 2592000}
    --   ]}]

    namespaces_json JSONB NOT NULL DEFAULT '[]'::jsonb,
    -- namespaces_json example:
    -- [{"id": "uuid", "name": "chat-api", "base_path": "/v1/chat",
    --   "description": "LLM chat endpoints"},
    --  {"id": "uuid", "name": "embeddings-api", "base_path": "/v1/embeddings"}]

    integrations_json JSONB NOT NULL DEFAULT '{}'::jsonb,
    -- integrations_json example:
    -- {"webhook": {"url": "https://...", "secret_hash": "sha256...",
    --    "events": ["quota_exhausted", "anomaly_detected"]},
    --  "slack": {"webhook_url": "https://..."},
    --  "prometheus": {"push_gateway_url": "https://..."},
    --  "stripe": {"customer_portal_enabled": true}}

    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_tenants_slug ON tenants (slug);
CREATE INDEX idx_tenants_plans ON tenants USING GIN (plans_json);
```

### policies

```sql
CREATE TABLE policies (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    name            TEXT NOT NULL,
    description     TEXT,
    is_active       BOOLEAN NOT NULL DEFAULT true,
    tags            TEXT[] DEFAULT '{}',

    config_json     JSONB NOT NULL,
    -- config_json example (sliding window):
    -- {"algorithm": "sliding_window", "dimension": "api_key",
    --  "default_limit": 1000, "window_seconds": 60,
    --  "burst_limit": 1200,
    --  "tokens_per_request": 1,
    --  "response_code": 429,
    --  "retry_after_mode": "dynamic",
    --  "namespace": "chat-api",
    --  "custom_dimension_key": null}

    -- config_json example (token bucket for AI metering):
    -- {"algorithm": "token_bucket", "dimension": "consumer",
    --  "default_limit": 100000, "window_seconds": 2592000,
    --  "refill_rate": 3.86, "refill_interval_ms": 1000,
    --  "tokens_per_request": 0,
    --  "token_source": "request_header",
    --  "token_header": "X-Token-Count",
    --  "cost_per_token_cents": 0.003,
    --  "response_code": 429}

    -- config_json example (concurrent connections):
    -- {"algorithm": "concurrent", "dimension": "consumer",
    --  "max_concurrent": 10,
    --  "response_code": 429,
    --  "retry_after_mode": "fixed",
    --  "retry_after_seconds": 5}

    overrides_json  JSONB NOT NULL DEFAULT '[]'::jsonb,
    -- overrides_json example:
    -- [{"consumer_external_id": "partner-acme", "override_type": "custom_limit",
    --   "limit": 50000, "window_seconds": 60, "reason": "Strategic partner",
    --   "expires_at": null, "created_by": "uuid"},
    --  {"consumer_external_id": "internal-gateway", "override_type": "bypass",
    --   "reason": "Internal service", "created_by": "uuid"},
    --  {"ip_range": "192.168.0.0/16", "override_type": "bypass",
    --   "reason": "Internal network"}]

    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, name)
);

CREATE INDEX idx_policies_tenant ON policies (tenant_id, is_active);
CREATE INDEX idx_policies_tags ON policies USING GIN (tags);
CREATE INDEX idx_policies_config ON policies USING GIN (config_json);
CREATE INDEX idx_policies_overrides ON policies USING GIN (overrides_json);
```

### consumers

```sql
CREATE TABLE consumers (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    external_id     TEXT NOT NULL,
    name            TEXT,
    plan_name       TEXT,
    organization_id UUID,
    is_active       BOOLEAN NOT NULL DEFAULT true,

    auth_json       JSONB NOT NULL DEFAULT '{}'::jsonb,
    -- auth_json example:
    -- {"type": "api_key", "key_prefix": "sk_live_",
    --  "key_hash": "sha256...", "scopes": ["chat", "embeddings"]}
    -- OR:
    -- {"type": "oauth_client", "client_id": "client_123",
    --  "issuer": "https://auth.acme.com"}

    quotas_json     JSONB NOT NULL DEFAULT '{}'::jsonb,
    -- quotas_json example (runtime usage state — synced from Redis periodically):
    -- {"api_requests": {"limit": 5000, "window_seconds": 60,
    --   "current": 234, "remaining": 4766, "resets_at": "2026-05-26T10:31:00Z"},
    --  "monthly_tokens": {"limit": 1000000, "window_seconds": 2592000,
    --   "current": 456789, "remaining": 543211, "resets_at": "2026-06-01T00:00:00Z"},
    --  "monthly_cost_cents": {"limit": 50000, "current": 12340,
    --   "remaining": 37660, "resets_at": "2026-06-01T00:00:00Z"}}

    usage_summary_json JSONB NOT NULL DEFAULT '{}'::jsonb,
    -- usage_summary_json example (aggregated):
    -- {"today": {"requests": 12450, "tokens": 89230, "denied": 23, "cost_cents": 267},
    --  "this_week": {"requests": 67800, "tokens": 445600, "denied": 89},
    --  "this_month": {"requests": 234500, "tokens": 1567800, "denied": 345},
    --  "last_request_at": "2026-05-26T10:30:45Z",
    --  "peak_rps_today": 42}

    metadata        JSONB DEFAULT '{}'::jsonb,
    -- metadata example:
    -- {"company": "Acme Corp", "stripe_customer_id": "cus_123",
    --  "contact_email": "dev@acme.com", "notes": "Enterprise contract signed 2026-Q1"}

    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, external_id)
);

CREATE INDEX idx_consumers_tenant_plan ON consumers (tenant_id, plan_name);
CREATE INDEX idx_consumers_org ON consumers (organization_id) WHERE organization_id IS NOT NULL;
CREATE INDEX idx_consumers_auth ON consumers USING GIN (auth_json);
CREATE INDEX idx_consumers_quotas ON consumers USING GIN (quotas_json);
```

### usage_log

```sql
CREATE TABLE usage_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL,
    consumer_id     UUID NOT NULL,
    policy_id       UUID NOT NULL,
    endpoint        TEXT,
    timestamp       TIMESTAMPTZ NOT NULL DEFAULT now(),
    tokens_consumed INTEGER NOT NULL DEFAULT 1,
    cost_cents      INTEGER,
    was_allowed     BOOLEAN NOT NULL,
    remaining       BIGINT,
    limit_value     BIGINT NOT NULL,
    ip_address      INET,
    latency_us      INTEGER
) PARTITION BY RANGE (timestamp);

CREATE INDEX idx_usage_consumer_time ON usage_log (consumer_id, timestamp DESC);
CREATE INDEX idx_usage_tenant_denied ON usage_log (tenant_id, timestamp DESC)
    WHERE was_allowed = false;
```

### ai_suggestions

```sql
CREATE TABLE ai_suggestions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    suggestion_type TEXT NOT NULL CHECK (suggestion_type IN (
                        'predictive_exhaustion', 'anomaly_detection', 'limit_recommendation',
                        'plan_upgrade_suggestion', 'abuse_detection', 'cost_optimization',
                        'natural_language_policy', 'traffic_pattern_analysis',
                        'burst_config_recommendation', 'consumer_segmentation'
                    )),
    entity_type     TEXT NOT NULL CHECK (entity_type IN ('consumer', 'policy', 'plan', 'tenant')),
    entity_id       UUID NOT NULL,
    suggestion      JSONB NOT NULL,
    confidence      NUMERIC(5,4),
    model_version   TEXT,
    status          TEXT NOT NULL DEFAULT 'pending' CHECK (status IN (
                        'pending', 'accepted', 'rejected', 'expired'
                    )),
    accepted_by     UUID,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_ai_entity ON ai_suggestions (entity_type, entity_id);
CREATE INDEX idx_ai_tenant_type ON ai_suggestions (tenant_id, suggestion_type);
```

### audit_log

```sql
CREATE TABLE audit_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL,
    actor_id        UUID,
    actor_type      TEXT NOT NULL CHECK (actor_type IN (
                        'user', 'service_account', 'system', 'ai', 'gateway', 'webhook'
                    )),
    action          TEXT NOT NULL,
    entity_type     TEXT NOT NULL,
    entity_id       UUID NOT NULL,
    diff            JSONB,
    ip_address      INET,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
) PARTITION BY RANGE (created_at);

CREATE INDEX idx_audit_tenant_time ON audit_log (tenant_id, created_at DESC);
CREATE INDEX idx_audit_entity ON audit_log (entity_type, entity_id);
```

---

## Example Queries

### Policy evaluation lookup (single document)

```sql
SELECT config_json, overrides_json
FROM policies
WHERE tenant_id = $1 AND name = $2 AND is_active = true;
```

### Consumer quota check with plan resolution

```sql
SELECT c.external_id, c.plan_name, c.quotas_json, c.auth_json,
       t.plans_json
FROM consumers c
JOIN tenants t ON t.id = c.tenant_id
WHERE c.tenant_id = $1 AND c.external_id = $2;
```

### Find consumers approaching quota exhaustion

```sql
SELECT external_id, name, plan_name,
       quotas_json->'monthly_tokens'->>'current' AS tokens_used,
       quotas_json->'monthly_tokens'->>'limit' AS token_limit
FROM consumers
WHERE tenant_id = $1
  AND (quotas_json->'monthly_tokens'->>'current')::bigint >
      (quotas_json->'monthly_tokens'->>'limit')::bigint * 0.8;
```

### Denied requests by consumer (last 24h)

```sql
SELECT consumer_id, COUNT(*) AS denied_count,
       SUM(tokens_consumed) AS tokens_denied
FROM usage_log
WHERE tenant_id = $1
  AND was_allowed = false
  AND timestamp > now() - interval '24 hours'
GROUP BY consumer_id
ORDER BY denied_count DESC;
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Core Platform | 1 | tenants (embeds users, plans, namespaces, integrations) |
| Policies | 1 | policies (embeds algorithm config, overrides) |
| Consumers | 1 | consumers (embeds auth, quotas, usage summary, metadata) |
| Usage | 1 | usage_log (partitioned by timestamp) |
| AI & Audit | 2 | ai_suggestions, audit_log (partitioned) |
| **Total** | **6** | |

---

## Key Design Decisions

1. **Policy config is algorithm-polymorphic JSONB** — sliding window, token bucket, leaky bucket, and concurrent limits each have different parameters. JSONB avoids algorithm-specific nullable columns and makes adding new algorithms a zero-migration change.

2. **Plans embedded on tenant** — `tenants.plans_json` stores the plan catalogue with per-plan limit arrays. Consumers reference plans by name, and the application layer resolves limits at check time by joining the consumer's plan with the tenant's plan catalogue.

3. **Consumer quotas as synced JSONB** — `consumers.quotas_json` is periodically synced from Redis counter state, providing a queryable snapshot of current usage for the dashboard and alerting without hitting Redis for every API call.

4. **Overrides embedded on policy** — `policies.overrides_json` stores per-consumer and per-IP exceptions directly on the policy, enabling the evaluation path to load a single document and resolve overrides without a separate table lookup.

5. **Usage log stays relational** — despite JSONB elsewhere, the usage log is high-volume append-only data best served by partitioned relational columns for efficient time-range queries and aggregation.

6. **Token source configuration** — `config_json.token_source` and `config_json.token_header` enable the AI-native metering feature: the gateway reads token count from a response header (e.g., `X-Token-Count` from an LLM proxy) and consumes that many tokens from the quota.

7. **Cost metering alongside token metering** — `config_json.cost_per_token_cents` enables cost-based caps alongside token-based caps, supporting the "cap monthly spend" use case identified in the features survey.

8. **Usage summary on consumer** — `consumers.usage_summary_json` stores pre-aggregated daily/weekly/monthly usage, enabling the self-serve customer portal to render usage dashboards without scanning the full usage log.

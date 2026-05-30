# Data Model Suggestion 1: Entity-Centric Normalized Relational

> Project: Rate Limiting as a Service · Created: 2026-05-26

## Philosophy

Every concept in the rate-limiting domain — tenants, policies, plans, consumers, namespaces, overrides, and usage records — gets its own table with strict foreign-key relationships. This mirrors how Tyk separates API definitions from policies from keys, and how Kong's Admin API exposes routes, services, consumers, and plugins as distinct REST resources with cross-references.

The normalized approach ensures that quota plans can be shared across consumers without duplication, policies can reference multiple dimensions independently, and usage records are queryable by any combination of consumer, namespace, or time window. Override rules (bypass for internal services, custom limits for strategic partners) are first-class entities rather than embedded exceptions.

This model is best for teams building an enterprise-grade rate-limiting control plane where plan management, multi-dimensional quotas, and detailed usage analytics are core product surfaces.

**Best for:** Enterprise rate-limiting platforms where quota plan management, multi-dimensional policy enforcement, and detailed per-consumer usage analytics are first-class requirements.

**Trade-offs:**
- (+) Full referential integrity — consumers cannot reference non-existent plans, policies link to valid namespaces
- (+) Each table maps cleanly to an OpenAPI resource for the management REST API
- (+) Plan limits as separate rows enable multi-dimensional quotas (per-minute + per-day + per-month) without JSONB
- (+) Usage log partitioned by time for efficient retention and analytics
- (-) More tables (14) means more JOINs for the policy evaluation hot path
- (-) Counter state lives in Redis at runtime; Postgres stores configuration and history, not live counters
- (-) Plan changes require updating junction relationships across consumers

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| RFC 6585 (HTTP 429) | `policies.response_code` defaults to 429; `policies.retry_after_mode` controls `Retry-After` header generation |
| IETF Draft RateLimit Headers | `policies.header_format` selects between IETF draft (`RateLimit`, `RateLimit-Policy`) and legacy (`X-RateLimit-*`) response headers |
| Envoy RLS Proto | `namespaces` and `policies` map to Envoy descriptor keys and domain configuration |
| OpenAPI 3.1 | Each table maps to an API resource; rate limiting metadata documented in OpenAPI responses |
| OWASP API4:2023 | Policies cover request rate, payload size, and compute cost — addressing the full scope of "Unrestricted Resource Consumption" |
| OAuth 2.0 / OIDC | `users` support OIDC SSO; `consumers.auth_type` supports OAuth client credentials |
| ISO/IEC 27001 | Audit log with actor/action/diff supports Annex A 8.20 evidence requirements |
| Redis RESP | `policies.algorithm` maps to specific Redis Lua script implementations (INCR, ZADD, token bucket) |
| NIST SP 800-53 SC-5 | Rate limiting directly addresses DoS protection control |

---

## Core Platform Tables

### tenants

```sql
CREATE TABLE tenants (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            TEXT NOT NULL,
    slug            TEXT NOT NULL UNIQUE,
    plan            TEXT NOT NULL DEFAULT 'free' CHECK (plan IN ('free', 'pro', 'enterprise', 'self_hosted')),
    redis_cluster_url TEXT,
    redis_sentinel_url TEXT,
    failover_mode   TEXT NOT NULL DEFAULT 'fail_open' CHECK (failover_mode IN ('fail_open', 'fail_closed')),
    header_format   TEXT NOT NULL DEFAULT 'ietf_draft' CHECK (header_format IN (
                        'ietf_draft', 'legacy_x_ratelimit', 'both'
                    )),
    webhook_url     TEXT,
    webhook_secret_hash TEXT,
    max_policies    INTEGER NOT NULL DEFAULT 50,
    max_consumers   INTEGER NOT NULL DEFAULT 1000,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

### users

```sql
CREATE TABLE users (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    email           TEXT NOT NULL,
    name            TEXT NOT NULL,
    role            TEXT NOT NULL DEFAULT 'viewer' CHECK (role IN (
                        'owner', 'admin', 'operator', 'viewer', 'service_account'
                    )),
    oidc_subject    TEXT,
    api_key_hash    TEXT,
    api_key_prefix  TEXT,
    scopes          TEXT[] DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, email)
);

CREATE INDEX idx_users_tenant ON users (tenant_id);
CREATE INDEX idx_users_api_prefix ON users (api_key_prefix) WHERE api_key_prefix IS NOT NULL;
```

---

## Policy & Plan Tables

### namespaces

```sql
CREATE TABLE namespaces (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    name            TEXT NOT NULL,
    description     TEXT,
    base_path       TEXT,
    tags            TEXT[] DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, name)
);

CREATE INDEX idx_namespaces_tenant ON namespaces (tenant_id);
```

### policies

```sql
CREATE TABLE policies (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    namespace_id    UUID REFERENCES namespaces(id),
    name            TEXT NOT NULL,
    description     TEXT,
    algorithm       TEXT NOT NULL DEFAULT 'sliding_window' CHECK (algorithm IN (
                        'fixed_window', 'sliding_window', 'token_bucket',
                        'leaky_bucket', 'concurrent'
                    )),
    dimension       TEXT NOT NULL DEFAULT 'api_key' CHECK (dimension IN (
                        'api_key', 'ip', 'consumer', 'endpoint', 'service',
                        'user', 'organization', 'custom'
                    )),
    custom_dimension_key TEXT,
    limit_value     BIGINT NOT NULL,
    window_seconds  INTEGER NOT NULL DEFAULT 60,
    burst_limit     BIGINT,
    tokens_per_request INTEGER NOT NULL DEFAULT 1,
    cost_per_request_cents INTEGER,
    refill_rate     NUMERIC(12,4),
    refill_interval_ms INTEGER,
    max_concurrent  INTEGER,
    response_code   INTEGER NOT NULL DEFAULT 429,
    retry_after_mode TEXT NOT NULL DEFAULT 'dynamic' CHECK (retry_after_mode IN (
                        'dynamic', 'fixed', 'none'
                    )),
    retry_after_seconds INTEGER,
    priority        INTEGER NOT NULL DEFAULT 0,
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, name)
);

CREATE INDEX idx_policies_tenant_ns ON policies (tenant_id, namespace_id);
CREATE INDEX idx_policies_dimension ON policies (tenant_id, dimension);
```

### plans

```sql
CREATE TABLE plans (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    name            TEXT NOT NULL,
    display_name    TEXT NOT NULL,
    description     TEXT,
    tier_order      INTEGER NOT NULL DEFAULT 0,
    is_default      BOOLEAN NOT NULL DEFAULT false,
    monthly_cost_cents BIGINT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, name)
);

CREATE INDEX idx_plans_tenant ON plans (tenant_id, tier_order);
```

### plan_limits

```sql
CREATE TABLE plan_limits (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    plan_id         UUID NOT NULL REFERENCES plans(id) ON DELETE CASCADE,
    policy_id       UUID NOT NULL REFERENCES policies(id),
    limit_value     BIGINT NOT NULL,
    window_seconds  INTEGER NOT NULL,
    burst_limit     BIGINT,
    tokens_per_request INTEGER NOT NULL DEFAULT 1,
    monthly_token_quota BIGINT,
    monthly_cost_cap_cents BIGINT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (plan_id, policy_id)
);

CREATE INDEX idx_plan_limits_plan ON plan_limits (plan_id);
CREATE INDEX idx_plan_limits_policy ON plan_limits (policy_id);
```

---

## Consumer Tables

### consumers

```sql
CREATE TABLE consumers (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    external_id     TEXT NOT NULL,
    name            TEXT,
    plan_id         UUID REFERENCES plans(id),
    organization_id UUID,
    auth_type       TEXT NOT NULL DEFAULT 'api_key' CHECK (auth_type IN (
                        'api_key', 'oauth_client', 'jwt_claim', 'ip_allowlist', 'custom'
                    )),
    api_key_hash    TEXT,
    api_key_prefix  TEXT,
    is_active       BOOLEAN NOT NULL DEFAULT true,
    is_bypass       BOOLEAN NOT NULL DEFAULT false,
    bypass_reason   TEXT,
    metadata        JSONB DEFAULT '{}'::jsonb,
    -- metadata example:
    -- {"company": "Acme Corp", "tier": "enterprise",
    --  "stripe_customer_id": "cus_123", "contact_email": "dev@acme.com"}
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, external_id)
);

CREATE INDEX idx_consumers_tenant_plan ON consumers (tenant_id, plan_id);
CREATE INDEX idx_consumers_api_prefix ON consumers (api_key_prefix) WHERE api_key_prefix IS NOT NULL;
CREATE INDEX idx_consumers_org ON consumers (organization_id) WHERE organization_id IS NOT NULL;
```

### override_rules

```sql
CREATE TABLE override_rules (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    consumer_id     UUID REFERENCES consumers(id),
    policy_id       UUID NOT NULL REFERENCES policies(id),
    override_type   TEXT NOT NULL CHECK (override_type IN (
                        'custom_limit', 'bypass', 'throttle', 'block'
                    )),
    limit_value     BIGINT,
    window_seconds  INTEGER,
    burst_limit     BIGINT,
    reason          TEXT NOT NULL,
    expires_at      TIMESTAMPTZ,
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_by      UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_overrides_consumer ON override_rules (consumer_id, policy_id);
CREATE INDEX idx_overrides_policy ON override_rules (policy_id);
CREATE INDEX idx_overrides_active ON override_rules (tenant_id, is_active, expires_at);
```

---

## Usage & Analytics Tables

### usage_log

```sql
CREATE TABLE usage_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL,
    consumer_id     UUID NOT NULL,
    policy_id       UUID NOT NULL,
    namespace_id    UUID,
    endpoint        TEXT,
    timestamp       TIMESTAMPTZ NOT NULL DEFAULT now(),
    tokens_consumed INTEGER NOT NULL DEFAULT 1,
    cost_cents      INTEGER,
    was_allowed     BOOLEAN NOT NULL,
    remaining       BIGINT,
    limit_value     BIGINT NOT NULL,
    window_seconds  INTEGER NOT NULL,
    ip_address      INET,
    user_agent      TEXT,
    response_code   INTEGER,
    latency_us      INTEGER
) PARTITION BY RANGE (timestamp);

CREATE INDEX idx_usage_consumer_time ON usage_log (consumer_id, timestamp DESC);
CREATE INDEX idx_usage_policy_time ON usage_log (policy_id, timestamp DESC);
CREATE INDEX idx_usage_tenant_denied ON usage_log (tenant_id, timestamp DESC)
    WHERE was_allowed = false;
```

### alerts

```sql
CREATE TABLE alerts (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    consumer_id     UUID REFERENCES consumers(id),
    policy_id       UUID REFERENCES policies(id),
    alert_type      TEXT NOT NULL CHECK (alert_type IN (
                        'threshold_warning', 'quota_exhausted', 'anomaly_detected',
                        'burst_spike', 'approaching_limit', 'cost_cap_warning',
                        'predictive_exhaustion'
                    )),
    severity        TEXT NOT NULL DEFAULT 'warning' CHECK (severity IN ('info', 'warning', 'critical')),
    threshold_pct   NUMERIC(5,2),
    current_usage   BIGINT,
    limit_value     BIGINT,
    message         TEXT NOT NULL,
    notification_channels TEXT[] DEFAULT '{}',
    acknowledged_by UUID REFERENCES users(id),
    acknowledged_at TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_alerts_tenant_time ON alerts (tenant_id, created_at DESC);
CREATE INDEX idx_alerts_consumer ON alerts (consumer_id, created_at DESC);
CREATE INDEX idx_alerts_unacked ON alerts (tenant_id, created_at DESC)
    WHERE acknowledged_at IS NULL;
```

---

## AI & Audit Tables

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
    entity_type     TEXT NOT NULL CHECK (entity_type IN ('consumer', 'policy', 'plan', 'namespace', 'tenant')),
    entity_id       UUID NOT NULL,
    suggestion      JSONB NOT NULL,
    confidence      NUMERIC(5,4),
    model_version   TEXT,
    status          TEXT NOT NULL DEFAULT 'pending' CHECK (status IN (
                        'pending', 'accepted', 'rejected', 'expired'
                    )),
    accepted_by     UUID REFERENCES users(id),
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

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Core Platform | 2 | tenants, users |
| Policies & Plans | 4 | namespaces, policies, plans, plan_limits |
| Consumers | 2 | consumers, override_rules |
| Usage & Analytics | 2 | usage_log (partitioned), alerts |
| AI & Audit | 2 | ai_suggestions, audit_log (partitioned) |
| **Total** | **12** | |

---

## Key Design Decisions

1. **Policies and plans are separate entities** — a policy defines the algorithm and dimensions, while a plan assigns specific limit values to policies for a customer tier. This enables the same policy (e.g., "API requests per minute") to have different limits for Free (100) vs. Enterprise (10,000) plans.

2. **Multi-dimensional quotas via plan_limits** — each `plan_limits` row links a plan to a policy with specific values. A Pro plan can have both "1,000 requests/minute" and "100,000 tokens/month" as separate limits on the same consumer.

3. **Token and cost metering as first-class columns** — `policies.tokens_per_request` and `policies.cost_per_request_cents` address the AI-native metering requirement. LLM API calls consume N tokens per request rather than always 1.

4. **Namespaces for route grouping** — `namespaces` group related endpoints (e.g., `/v1/chat/*`, `/v1/embeddings/*`) so policies can be applied at the namespace level without per-endpoint configuration.

5. **Override rules for exceptions** — `override_rules` enables temporary or permanent per-consumer overrides (higher limits for strategic partners, blocks for abusive consumers) without modifying the base plan.

6. **Bypass consumers** — `consumers.is_bypass` flags internal services and trusted partners that should skip rate limit checks entirely, matching Tyk's bypass rule pattern.

7. **IETF draft header support** — `tenants.header_format` selects between the emerging IETF standard (`RateLimit`, `RateLimit-Policy`) and the legacy `X-RateLimit-*` convention, addressing the header fragmentation noted in the standards research.

8. **Fail-open vs. fail-closed** — `tenants.failover_mode` configures whether requests are allowed or rejected when the Redis counter store is unavailable, matching Upstash's configurable fail-open behaviour.

9. **Usage log partitioned by time** — high-volume request logs are partitioned for efficient retention management and time-range analytics. Aggregated metrics for dashboards are computed from this table.

10. **Consumer organization hierarchy** — `consumers.organization_id` enables hierarchical quotas where individual consumer usage aggregates to organization-level limits.

# Data Model Suggestion 3: Event-Sourced / Audit-First

> Project: Rate Limiting as a Service · Created: 2026-05-26

## Philosophy

Every change to rate-limiting configuration — policy creation, plan assignment, consumer registration, override application, quota reset — and every enforcement decision (allowed, denied, throttled) is recorded as an immutable event in a single append-only store. The current state of any policy, consumer, or quota is derived by replaying its event stream. Read-optimised materialised views serve the hot paths: policy evaluation, consumer quota display, and usage analytics.

This architecture is a natural fit for rate limiting because enforcement decisions are inherently events ("consumer X was rate-limited at time T under policy Y"), audit trails of configuration changes are a compliance requirement (ISO 27001 Annex A 8.20), and the ability to replay historical traffic against modified policies enables what-if analysis ("how many requests would have been denied under the proposed stricter limits?").

The event-sourced model also enables the AI-native angle: anomaly detection subscribes to the enforcement event stream in real time, predictive quota exhaustion is computed from historical consumption events, and natural-language policy authoring produces `policy.created` events that are indistinguishable from manually configured policies.

**Best for:** Platforms where complete enforcement audit trails, configuration change history, traffic replay for what-if analysis, and real-time AI-driven anomaly detection are core requirements.

**Trade-offs:**
- (+) Complete audit trail by construction — every configuration change and enforcement decision is an event
- (+) Traffic replay: re-evaluate historical requests against modified policies to test limit changes before deployment
- (+) Anomaly detection as a stream consumer — real-time alerting without polling
- (+) Configuration rollback is trivial — replay events up to a prior timestamp
- (-) Policy evaluation hot path requires a read model — cannot query the event store at check time
- (-) Higher write amplification — every rate-limit check generates an event
- (-) Eventual consistency between event writes and read model updates
- (-) Event volume is proportional to request traffic, requiring aggressive partitioning and retention

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| CloudEvents 1.0 | Every event follows CloudEvents envelope: `ce_source`, `ce_type`, `ce_specversion`, `ce_time` |
| RFC 6585 (HTTP 429) | `enforcement.*` events record response code and headers returned to the client |
| IETF Draft RateLimit Headers | Header values (limit, remaining, reset) captured in enforcement events for audit |
| Envoy RLS Proto | Policy configuration events map to Envoy descriptor domain updates |
| OWASP API4:2023 | Enforcement events cover request rate, tokens, and cost — full resource consumption audit |
| ISO/IEC 27001 | Immutable event store satisfies Annex A 8.20 evidence requirements |
| OAuth 2.0 | Consumer authentication events create auditable identity trail |
| NIST SP 800-53 SC-5 | Enforcement event stream provides evidence of DoS protection control effectiveness |

---

## Infrastructure Tables

### event_store

```sql
CREATE TABLE event_store (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    stream_type     TEXT NOT NULL CHECK (stream_type IN (
                        'tenant', 'user', 'policy', 'plan', 'consumer',
                        'namespace', 'enforcement', 'alert', 'ai', 'config'
                    )),
    stream_id       UUID NOT NULL,
    sequence_number BIGINT NOT NULL,
    event_type      TEXT NOT NULL,
    event_data      JSONB NOT NULL,
    actor_id        UUID,
    actor_type      TEXT NOT NULL CHECK (actor_type IN (
                        'user', 'service_account', 'system', 'ai', 'gateway',
                        'webhook', 'scheduler', 'anomaly_detector'
                    )),
    tenant_id       UUID NOT NULL,
    ce_source       TEXT NOT NULL,
    ce_type         TEXT NOT NULL,
    ce_specversion  TEXT NOT NULL DEFAULT '1.0',
    ce_time         TIMESTAMPTZ NOT NULL DEFAULT now(),
    schema_version  TEXT NOT NULL DEFAULT '1.0',
    correlation_id  UUID,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (stream_type, stream_id, sequence_number)
) PARTITION BY RANGE (created_at);

CREATE INDEX idx_events_stream ON event_store (stream_type, stream_id, sequence_number);
CREATE INDEX idx_events_tenant_time ON event_store (tenant_id, created_at DESC);
CREATE INDEX idx_events_type ON event_store (event_type, created_at DESC);
CREATE INDEX idx_events_correlation ON event_store (correlation_id) WHERE correlation_id IS NOT NULL;
```

### stream_snapshots

```sql
CREATE TABLE stream_snapshots (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    stream_type     TEXT NOT NULL,
    stream_id       UUID NOT NULL,
    sequence_number BIGINT NOT NULL,
    snapshot_data   JSONB NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE UNIQUE INDEX idx_snapshots_stream ON stream_snapshots (stream_type, stream_id, sequence_number DESC);
```

### projection_checkpoints

```sql
CREATE TABLE projection_checkpoints (
    projection_name TEXT PRIMARY KEY,
    last_event_id   UUID NOT NULL,
    last_sequence   BIGINT NOT NULL,
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

---

## Event Types by Stream

### tenant stream
- `tenant.created` — name, slug, plan
- `tenant.plan_changed` — old_plan, new_plan
- `tenant.redis_configured` — cluster_url, sentinel_url, failover_mode
- `tenant.header_format_set` — format (ietf_draft/legacy/both)
- `tenant.webhook_configured` — url, events, secret_hash
- `tenant.integration_added` — type (slack/prometheus/stripe), config
- `tenant.integration_removed` — type

### user stream
- `user.created` — email, name, role
- `user.role_changed` — old_role, new_role
- `user.api_key_created` — key_prefix, scopes
- `user.api_key_revoked` — key_prefix, reason
- `user.deactivated` — reason

### policy stream
- `policy.created` — name, algorithm, dimension, default_limit, window_seconds, tokens_per_request
- `policy.config_updated` — changed fields with old/new values
- `policy.algorithm_changed` — old_algorithm, new_algorithm, migration_strategy
- `policy.token_metering_enabled` — token_source, token_header, cost_per_token_cents
- `policy.cost_cap_configured` — monthly_cap_cents, alert_thresholds
- `policy.override_added` — consumer_external_id, override_type, limit, reason, expires_at
- `policy.override_removed` — consumer_external_id, reason
- `policy.bypass_added` — consumer_external_id_or_ip, reason
- `policy.activated` — reason
- `policy.deactivated` — reason

### plan stream
- `plan.created` — name, display_name, tier_order, monthly_cost_cents
- `plan.limit_added` — policy_name, limit_value, window_seconds, tokens_per_request
- `plan.limit_updated` — policy_name, old_limit, new_limit
- `plan.limit_removed` — policy_name, reason
- `plan.cost_cap_set` — monthly_cost_cap_cents
- `plan.archived` — reason, migration_target_plan

### consumer stream
- `consumer.registered` — external_id, name, plan_name, auth_type
- `consumer.plan_assigned` — plan_name, assigned_by
- `consumer.plan_upgraded` — old_plan, new_plan, reason
- `consumer.plan_downgraded` — old_plan, new_plan, reason
- `consumer.api_key_issued` — key_prefix
- `consumer.api_key_rotated` — old_prefix, new_prefix
- `consumer.bypassed` — reason, bypassed_by
- `consumer.bypass_removed` — reason
- `consumer.blocked` — reason, blocked_by
- `consumer.unblocked` — reason
- `consumer.quota_reset` — policy_name, old_usage, reset_by
- `consumer.metadata_updated` — changed fields
- `consumer.deactivated` — reason

### namespace stream
- `namespace.created` — name, base_path, description
- `namespace.updated` — changed fields
- `namespace.archived` — reason

### enforcement stream
- `enforcement.allowed` — consumer_external_id, policy_name, tokens_consumed, remaining, limit, window_seconds, ip_address, endpoint, latency_us
- `enforcement.denied` — consumer_external_id, policy_name, tokens_requested, limit, window_seconds, ip_address, endpoint, response_code, retry_after_seconds
- `enforcement.throttled` — consumer_external_id, policy_name, delay_ms, reason
- `enforcement.bypassed` — consumer_external_id, policy_name, bypass_reason
- `enforcement.failover_allowed` — consumer_external_id, policy_name, failover_mode, redis_error
- `enforcement.failover_denied` — consumer_external_id, policy_name, failover_mode, redis_error
- `enforcement.quota_exhausted` — consumer_external_id, policy_name, limit, window_resets_at
- `enforcement.cost_cap_reached` — consumer_external_id, monthly_spent_cents, cap_cents

### alert stream
- `alert.threshold_warning` — consumer_external_id, policy_name, current_pct, threshold_pct
- `alert.quota_exhausted` — consumer_external_id, policy_name
- `alert.anomaly_detected` — consumer_external_id, anomaly_type, severity, details
- `alert.burst_spike` — consumer_external_id, current_rps, baseline_rps, deviation_pct
- `alert.cost_cap_warning` — consumer_external_id, current_cents, cap_cents, pct_used
- `alert.predictive_exhaustion` — consumer_external_id, policy_name, predicted_exhaustion_at, confidence
- `alert.acknowledged` — alert_event_id, acknowledged_by
- `alert.resolved` — alert_event_id, resolution

### ai stream
- `ai.anomaly_flagged` — consumer_external_id, anomaly_type, baseline_pattern, current_pattern, confidence
- `ai.limit_recommended` — policy_name, current_limit, recommended_limit, reasoning
- `ai.plan_upgrade_suggested` — consumer_external_id, current_plan, suggested_plan, usage_evidence
- `ai.abuse_detected` — consumer_external_id, abuse_pattern, confidence, recommended_action
- `ai.traffic_pattern_analyzed` — consumer_external_id, pattern_summary, seasonal_factors
- `ai.natural_language_policy_parsed` — input_text, parsed_config, confidence
- `ai.predictive_exhaustion_computed` — consumer_external_id, policy_name, estimated_exhaustion_at
- `ai.suggestion_accepted` — suggestion_event_id, accepted_by
- `ai.suggestion_rejected` — suggestion_event_id, rejected_by, reason

### config stream
- `config.default_algorithm_set` — algorithm
- `config.retention_policy_set` — enforcement_days, config_days
- `config.global_rate_limit_set` — max_checks_per_second

---

## Read Models

### rm_policy_config

Materialised view serving the policy evaluation hot path — loaded into Redis or used directly.

```sql
CREATE TABLE rm_policy_config (
    id              UUID PRIMARY KEY,
    tenant_id       UUID NOT NULL,
    name            TEXT NOT NULL,
    algorithm       TEXT NOT NULL,
    dimension       TEXT NOT NULL,
    default_limit   BIGINT NOT NULL,
    window_seconds  INTEGER NOT NULL,
    burst_limit     BIGINT,
    tokens_per_request INTEGER NOT NULL DEFAULT 1,
    token_source    TEXT,
    token_header    TEXT,
    cost_per_token_cents NUMERIC(10,6),
    refill_rate     NUMERIC(12,4),
    refill_interval_ms INTEGER,
    max_concurrent  INTEGER,
    response_code   INTEGER NOT NULL DEFAULT 429,
    retry_after_mode TEXT NOT NULL DEFAULT 'dynamic',
    is_active       BOOLEAN NOT NULL DEFAULT true,
    namespace_name  TEXT,
    overrides       JSONB NOT NULL DEFAULT '[]'::jsonb,
    updated_at      TIMESTAMPTZ NOT NULL
);

CREATE UNIQUE INDEX idx_policy_config_tenant_name ON rm_policy_config (tenant_id, name);
```

### rm_consumer_quotas

Materialised view of consumer state and current quota usage for dashboard and alerting.

```sql
CREATE TABLE rm_consumer_quotas (
    id              UUID PRIMARY KEY,
    tenant_id       UUID NOT NULL,
    external_id     TEXT NOT NULL,
    name            TEXT,
    plan_name       TEXT,
    organization_id UUID,
    is_active       BOOLEAN NOT NULL,
    is_bypass       BOOLEAN NOT NULL DEFAULT false,
    auth_type       TEXT NOT NULL,
    api_key_prefix  TEXT,
    quotas          JSONB NOT NULL DEFAULT '{}'::jsonb,
    -- quotas example:
    -- {"api_requests": {"limit": 5000, "window_seconds": 60,
    --   "current": 234, "remaining": 4766, "resets_at": "..."},
    --  "monthly_tokens": {"limit": 1000000, "current": 456789,
    --   "remaining": 543211, "resets_at": "..."}}
    usage_today     JSONB NOT NULL DEFAULT '{}'::jsonb,
    -- usage_today example:
    -- {"requests": 12450, "tokens": 89230, "denied": 23,
    --  "cost_cents": 267, "peak_rps": 42}
    usage_this_month JSONB NOT NULL DEFAULT '{}'::jsonb,
    last_request_at TIMESTAMPTZ,
    risk_score      NUMERIC(5,4),
    updated_at      TIMESTAMPTZ NOT NULL
);

CREATE UNIQUE INDEX idx_consumer_quotas_tenant_ext ON rm_consumer_quotas (tenant_id, external_id);
CREATE INDEX idx_consumer_quotas_plan ON rm_consumer_quotas (tenant_id, plan_name);
CREATE INDEX idx_consumer_quotas_risk ON rm_consumer_quotas (tenant_id, risk_score DESC)
    WHERE risk_score > 0.7;
```

### rm_usage_dashboard

Materialised view of time-bucketed usage metrics for the operations dashboard.

```sql
CREATE TABLE rm_usage_dashboard (
    tenant_id       UUID NOT NULL,
    time_bucket     TIMESTAMPTZ NOT NULL,
    bucket_size     TEXT NOT NULL DEFAULT '1h' CHECK (bucket_size IN ('1m', '5m', '1h', '6h', '1d')),
    total_checks    BIGINT NOT NULL DEFAULT 0,
    allowed         BIGINT NOT NULL DEFAULT 0,
    denied          BIGINT NOT NULL DEFAULT 0,
    bypassed        BIGINT NOT NULL DEFAULT 0,
    failover        BIGINT NOT NULL DEFAULT 0,
    tokens_consumed BIGINT NOT NULL DEFAULT 0,
    cost_cents      BIGINT NOT NULL DEFAULT 0,
    avg_latency_us  INTEGER NOT NULL DEFAULT 0,
    p95_latency_us  INTEGER NOT NULL DEFAULT 0,
    p99_latency_us  INTEGER NOT NULL DEFAULT 0,
    per_policy      JSONB NOT NULL DEFAULT '{}'::jsonb,
    -- per_policy example:
    -- {"api_requests": {"allowed": 45000, "denied": 120},
    --  "monthly_tokens": {"allowed": 230000, "denied": 5}}
    per_consumer_top10 JSONB NOT NULL DEFAULT '[]'::jsonb,
    -- per_consumer_top10 example:
    -- [{"external_id": "acme", "checks": 12000, "denied": 45},
    --  {"external_id": "beta-co", "checks": 8900, "denied": 12}]
    denial_rate_pct NUMERIC(5,2) NOT NULL DEFAULT 0,
    PRIMARY KEY (tenant_id, time_bucket, bucket_size)
);

CREATE INDEX idx_usage_dashboard_time ON rm_usage_dashboard (tenant_id, time_bucket DESC);
```

### rm_alert_feed

Materialised view of active and recent alerts for the alert management UI.

```sql
CREATE TABLE rm_alert_feed (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL,
    alert_type      TEXT NOT NULL,
    severity        TEXT NOT NULL,
    consumer_external_id TEXT,
    policy_name     TEXT,
    message         TEXT NOT NULL,
    details         JSONB NOT NULL,
    -- details example:
    -- {"current_usage": 4800, "limit": 5000, "pct": 96,
    --  "predicted_exhaustion": "2026-05-26T11:15:00Z",
    --  "recommendation": "Upgrade to Pro plan or increase limit"}
    is_acknowledged BOOLEAN NOT NULL DEFAULT false,
    acknowledged_by TEXT,
    acknowledged_at TIMESTAMPTZ,
    source_event_id UUID NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL
);

CREATE INDEX idx_alert_feed_tenant ON rm_alert_feed (tenant_id, created_at DESC);
CREATE INDEX idx_alert_feed_unacked ON rm_alert_feed (tenant_id, created_at DESC)
    WHERE is_acknowledged = false;
CREATE INDEX idx_alert_feed_consumer ON rm_alert_feed (consumer_external_id, created_at DESC);
```

### rm_audit_timeline

Materialised view of human-readable configuration change history.

```sql
CREATE TABLE rm_audit_timeline (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL,
    timestamp       TIMESTAMPTZ NOT NULL,
    actor_name      TEXT NOT NULL,
    actor_type      TEXT NOT NULL,
    action_summary  TEXT NOT NULL,
    entity_type     TEXT NOT NULL,
    entity_id       UUID NOT NULL,
    entity_name     TEXT,
    diff_summary    JSONB,
    source_event_id UUID NOT NULL
);

CREATE INDEX idx_audit_timeline_tenant ON rm_audit_timeline (tenant_id, timestamp DESC);
CREATE INDEX idx_audit_timeline_entity ON rm_audit_timeline (entity_type, entity_id, timestamp DESC);
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Infrastructure | 3 | event_store (partitioned), stream_snapshots, projection_checkpoints |
| Read Models | 5 | rm_policy_config, rm_consumer_quotas, rm_usage_dashboard, rm_alert_feed, rm_audit_timeline |
| **Total** | **8** | |

---

## Key Design Decisions

1. **Enforcement decisions are events** — every rate-limit check produces an `enforcement.allowed` or `enforcement.denied` event. This creates a complete traffic audit trail and enables replay analysis (testing modified policies against historical traffic). However, high-traffic deployments may batch enforcement events or sample them to control event volume.

2. **Policy configuration and enforcement are separate streams** — configuration changes (policy.*, plan.*, consumer.*) are low-volume, high-value events. Enforcement events are high-volume, lower-value per event. Different retention policies apply: configuration events kept indefinitely, enforcement events retained for 30-90 days.

3. **Read model serves the evaluation hot path** — `rm_policy_config` is denormalised and pre-computed, loaded into Redis or served directly for sub-millisecond policy lookups. The event store is never queried during live rate-limit checks.

4. **Consumer quota state in a read model** — `rm_consumer_quotas` is synced from enforcement events and provides the self-serve portal view. Live quota checks still hit Redis; this read model powers the dashboard and alerting.

5. **Anomaly detection as event stream consumer** — the AI anomaly detector subscribes to `enforcement.*` events and emits `ai.anomaly_flagged` events when consumer traffic deviates from baseline patterns, enabling real-time abuse detection.

6. **What-if replay** — by replaying `enforcement.*` events against a modified `rm_policy_config`, operators can simulate "how many requests would have been denied under stricter limits?" before committing policy changes.

7. **Alert lifecycle as events** — alerts are events in the `alert` stream, enabling acknowledgement tracking and resolution history. The `rm_alert_feed` read model provides the UI-friendly view.

8. **Consumer risk score** — `rm_consumer_quotas.risk_score` is computed by the AI anomaly detector from enforcement event patterns, enabling the dashboard to highlight high-risk consumers without manual monitoring.

9. **Cost metering events** — `enforcement.cost_cap_reached` events enable automated notifications when consumers hit monthly spend caps, supporting the AI-native cost-based limiting feature.

10. **Natural-language policy as events** — `ai.natural_language_policy_parsed` events record the translation from natural language to policy configuration, creating an audit trail of AI-authored policies that is indistinguishable from manual configuration.

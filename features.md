# Rate Limiting as a Service — Feature & Functionality Survey

> Candidate #384 · Researched: 2026-05-02

## Solutions Analysed

| Tool | Type | Licence / Model | URL |
|------|------|-----------------|-----|
| Zuplo | SaaS API Gateway | Commercial | https://zuplo.com |
| Tyk | Open source / SaaS | MPL-2.0 (OSS gateway); commercial cloud | https://tyk.io |
| Apache APISIX | Open source API Gateway | Apache 2.0 | https://apisix.apache.org |
| Upstash Rate Limit | Open source library / SaaS | MIT (library); commercial Redis backend | https://upstash.com |
| Cloudflare Rate Limiting | Edge managed service | Commercial | https://www.cloudflare.com/products/rate-limiting/ |

## Feature Analysis by Solution

### Zuplo

**Core features**
- API gateway with token-based rate limiting purpose-built for AI agent traffic (2026 emphasis)
- Usage-based quota enforcement tied to API key, organisation, or custom dimension
- Multiple algorithms: token bucket for burst allowance, sliding window for smooth enforcement
- Developer-facing usage dashboards showing quota consumption per key in real time
- Plan-based quota tiers configurable via control plane without code deployments

**Differentiating features**
- Native support for token-counting limits (LLM token consumption per request) in addition to simple request counts — addresses the AI-native metering requirement that standard rate limiters cannot satisfy
- Policy-as-code: rate limit rules defined in TypeScript and deployed via CI/CD
- Built-in API documentation generation and developer portal alongside rate limiting

**UX patterns**
- Console for managing API keys, quota plans, and usage alerts
- Per-customer usage heatmap for support and billing teams
- Webhook notifications when customers approach or exceed quota thresholds

**Integration points**
- Stripe Billing for usage-based billing tied directly to quota consumption
- OpenAPI specification import for automatic route and limit configuration
- Vercel, Netlify, and Cloudflare Worker deployment targets

**Known gaps**
- Full-featured API management tool; not a pure rate-limiting microservice — heavier than needed for teams wanting only limit enforcement
- Limited self-hosted option; primarily cloud-delivered

**Licence / IP notes**
- Proprietary SaaS. Policy SDK open-sourced; gateway runtime is not.

---

### Tyk

**Core features**
- Open-source API gateway with pluggable rate-limit middleware
- Fixed-window and sliding-window algorithms; per-key, per-endpoint, and global rate limits
- Quota policies assignable to API keys with per-period reset (hourly, daily, monthly)
- Redis-backed distributed counter state for consistent enforcement across gateway instances
- Rate limit bypass rules for internal services and trusted partners

**Differentiating features**
- Full API lifecycle management (auth, transformation, analytics) in addition to rate limiting
- GraphQL-specific rate limiting by field complexity score, not just request count
- Tyk Operator for Kubernetes-native management of gateway resources as CRDs

**UX patterns**
- Tyk Dashboard: policy editor, API analytics, and developer portal in one console
- API key management with tiered quota plan assignment
- Real-time analytics on rate-limit hits, throttled requests, and quota utilisation

**Integration points**
- Redis (required for distributed state)
- Prometheus and Grafana for metrics export
- Any backend service via reverse-proxy configuration

**Known gaps**
- Redis is a hard dependency; operational overhead for teams not already running Redis
- Advanced features (MDCB multi-data-centre) require commercial licence
- Configuration complexity for non-trivial multi-tenant quota hierarchies

**Licence / IP notes**
- Gateway OSS: MPL-2.0 (weak copyleft; modifications to MPL-licensed files must be released, but proprietary code linking to it need not be). Enterprise Dashboard: commercial. No patent concerns identified.

---

### Apache APISIX

**Core features**
- Cloud-native API gateway with multiple pluggable rate-limit algorithms: limit-req (leaky bucket), limit-conn (concurrent connection limit), limit-count (fixed window with Redis or local counters)
- Per-route, per-consumer, and per-service limit configurations
- Redis-backed counters for cluster-wide distributed enforcement
- Lua-scriptable custom policies for complex multi-dimensional quota logic

**Differentiating features**
- CNCF project with strong Kubernetes-native integration (APISIX Ingress Controller)
- Hot-reload of rate-limit policy changes without gateway restart via etcd-backed configuration
- Plugin mechanism allows combining rate limiting with auth, logging, and transformation in a single request pipeline

**UX patterns**
- APISIX Dashboard (separate project) for route and plugin management
- Admin REST API for programmatic configuration via CI/CD pipelines

**Integration points**
- Redis Cluster or Redis Sentinel for high-availability counter storage
- Prometheus metrics endpoint for Grafana dashboards
- Kubernetes Ingress and Gateway API resources

**Known gaps**
- Dashboard is less polished than commercial alternatives
- Operational complexity: etcd cluster required alongside Redis and APISIX itself
- No managed cloud offering; fully self-hosted

**Licence / IP notes**
- Apache 2.0; fully permissive for commercial use. CNCF stewardship provides governance stability.

---

### Upstash Rate Limit

**Core features**
- Serverless-optimised rate-limit library backed by Upstash Redis (globally distributed REST API)
- Three algorithms out of the box: fixed window, sliding window, and token bucket
- Per-request token consumption customisation (consume N tokens per request rather than always 1)
- Multi-region Redis configuration to minimise counter-check latency for globally distributed workloads
- Fail-open mode (configurable) to allow traffic through when the Redis check fails

**Differentiating features**
- Designed specifically for edge runtimes: Cloudflare Workers (2 ms average latency), Vercel Edge, Deno Deploy, Fastly Compute
- No persistent server process required; pure library + managed Redis backend
- Caching of counter values within a hot edge function invocation reduces remote calls

**UX patterns**
- npm/Bun package with minimal boilerplate — functional in under 10 lines of code
- Upstash Console shows Redis usage and request counts per database

**Integration points**
- Next.js middleware, Hono, Remix, Astro, and any TypeScript/JavaScript runtime
- GitHub Actions for load testing limit configurations before deployment

**Known gaps**
- Rate limiting is the only feature; no developer portal, API key management, or quota plan management included
- Counter accuracy is eventual in multi-region mode; brief overruns possible during propagation window
- Not suitable as a standalone enterprise-grade rate-limiting service without additional application-layer logic

**Licence / IP notes**
- Client library: MIT. Upstash Redis backend: commercial SaaS. No patent concerns with token bucket or sliding window algorithm implementations.

---

## Cross-Cutting Feature Themes

### Table-Stakes Features
- Fixed-window and sliding-window algorithm support as a minimum
- Per-API-key and per-IP rate limit enforcement
- Redis-backed distributed counters for multi-instance consistency
- Standard HTTP 429 response with `Retry-After` header
- Basic usage dashboard showing current consumption against quota

### Differentiating Features
- Token-based / compute-cost-aware metering for AI agent traffic (tokens consumed, not just requests)
- Hierarchical multi-dimensional quotas (per-user within per-organisation limits)
- Edge-native enforcement at sub-5 ms p99 check latency
- Plan management control plane for assigning tiers to customers without code changes
- Graceful degradation: configurable fail-open vs. fail-closed when the counter store is unavailable

### Underserved Areas / Opportunities
- AI-native token metering: LLM token consumption counted directly, not proxied via request counts
- Cost-based limits: cap spend per customer per month rather than request counts
- Anomaly detection: flag customers whose usage pattern deviates sharply from their historical baseline before they breach limits
- Embeddable quota management portal for SaaS customers to self-serve their own usage insights

### AI-Augmentation Candidates
- Predictive quota exhaustion alerts warning customers before they hit limits
- Automated limit recommendation based on observed usage patterns and plan tier
- Anomalous traffic detection distinguishing legitimate spikes from abuse/misconfigured clients
- Natural-language policy authoring ("allow 1,000 requests per minute for Pro customers, 100 for Free")

## Legal & IP Summary

Apache APISIX (Apache 2.0) and the Upstash Rate Limit client library (MIT) are the most permissively licensed options. Tyk gateway is MPL-2.0 — modifications to gateway files require source disclosure, but proprietary application code that uses Tyk via its API is not affected. The core rate-limiting algorithms (token bucket, leaky bucket, sliding window, fixed window) are well-documented in academic literature and carry no patent protection. Redis's INCR and sorted-set commands used to implement counters are open-source primitives. Zuplo and Cloudflare Rate Limiting are proprietary SaaS; their specific implementation details (AI token metering, plan management APIs) would require independent re-engineering to replicate. No significant patent risk has been identified in this space for a new entrant building on standard algorithms and open data structures.

## Recommended Feature Scope

**Must-have (MVP)**:
- Fixed-window, sliding-window, and token-bucket algorithms selectable per route or API key
- Redis-backed distributed counters with sub-10 ms p99 check latency
- Per-key and per-IP dimension enforcement; configurable limit values per dimension
- Standard HTTP 429 response with `Retry-After` and `X-RateLimit-*` headers
- REST API control plane for creating and updating limit policies without redeployment
- Fail-open / fail-closed behaviour configurable per policy

**Should-have (v1.1)**:
- Hierarchical quota model: user-within-organisation aggregated limits
- Plan tier management: assign quota plans to customer accounts via control plane
- Real-time usage dashboard per customer and per plan tier
- Token-based metering for AI API traffic (count LLM tokens, not just HTTP requests)
- Prometheus metrics endpoint for operational alerting on 429 rates and counter check latency

**Nice-to-have (backlog)**:
- Self-serve customer usage portal showing consumption against quota with billing integration
- Anomaly detection flagging usage outliers before limit breach
- Cost-based limits capping monthly spend rather than request counts
- Edge-native enforcement via Cloudflare Worker or Vercel Edge middleware plugin
- Natural-language policy editor backed by LLM

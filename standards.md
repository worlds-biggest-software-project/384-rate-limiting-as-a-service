# Standards & API Reference

> Project: Rate Limiting as a Service · Generated: 2026-05-06

## Industry Standards & Specifications

### IETF / RFC Standards

**RFC 6585 — Additional HTTP Status Codes**
- URL: https://datatracker.ietf.org/doc/html/rfc6585 / https://www.rfc-editor.org/rfc/rfc6585
- Defines the HTTP `429 Too Many Requests` status code, which is the canonical signal that a client has exceeded a rate limit. Specifies that the response SHOULD include an explanation and MAY include a `Retry-After` header. Responses with status 429 MUST NOT be stored by caches.

**IETF Draft — RateLimit Header Fields for HTTP (draft-ietf-httpapi-ratelimit-headers)**
- URL: https://datatracker.ietf.org/doc/draft-ietf-httpapi-ratelimit-headers/ (draft-10, active as of 2026)
- Working Group: IETF HTTPAPI WG (https://ietf-wg-httpapi.github.io/ratelimit-headers/)
- Standardises three response header fields that servers can use to advertise their quota policies and current service limits so clients can avoid being throttled:
  - `RateLimit` — current quota state (limit, remaining, reset) in a structured field
  - `RateLimit-Policy` — describes the quota policy in effect (window duration, limit)
  - (Earlier drafts split into `RateLimit-Limit`, `RateLimit-Remaining`, `RateLimit-Reset`)
- Does not mandate a specific throttling algorithm. Quota hints are advisory — servers may still throttle compliant clients.
- Status: Internet-Draft (expires March 2026); widely referenced and partially implemented by major API providers.

**RFC 7231 — Hypertext Transfer Protocol (HTTP/1.1): Semantics and Content**
- URL: https://datatracker.ietf.org/doc/html/rfc7231
- Foundation for HTTP request/response semantics underpinning all rate limiting interactions, including the use of `Retry-After` headers.

**RFC 9110 — HTTP Semantics (supersedes RFC 7231)**
- URL: https://datatracker.ietf.org/doc/html/rfc9110
- The current authoritative HTTP semantics specification. Rate limiting responses and `Retry-After` usage are governed by this standard.

### W3C Standards

**W3C Fetch Standard**
- URL: https://fetch.spec.whatwg.org/
- Defines the Fetch API used in browsers; governs how rate limiting responses (429, response headers) are exposed to client-side JavaScript and service workers.

### Data Model & API Specifications

**OpenAPI Specification v3.1 / v3.2**
- URL: https://spec.openapis.org/oas/v3.2.0.html / https://swagger.io/specification/
- The de facto standard for documenting REST APIs. A Rate Limiting as a Service platform should expose its management API as an OpenAPI-described REST API. Rate limiting response codes (429) and headers (`RateLimit`, `Retry-After`) should be documented in the responses section of each endpoint. Note: OpenAPI does not yet define a built-in extension specifically for rate limiting metadata; vendors use custom `x-` extensions.

**Envoy Rate Limit Service Proto (gRPC)**
- URL: https://github.com/envoyproxy/ratelimit / https://www.envoyproxy.io/docs/envoy/latest/api-v3/extensions/filters/http/ratelimit/v3/rate_limit.proto
- The de facto gRPC/protobuf interface specification for external rate limiting services in service mesh environments. Envoy delegates quota decisions to a sidecar or remote service implementing this RPC contract. Implementations: Envoy's own reference Go service backed by Redis; compatible with Istio and similar service meshes.
- gRPC status code for exhausted quota: `RESOURCE_EXHAUSTED` (not `UNAVAILABLE`).

**Redis Serialization Protocol (RESP) / Redis Lua Scripting**
- URL: https://redis.io/docs/latest/develop/use-cases/rate-limiter/
- Redis is the dominant backend store for distributed rate limiters. Atomic Lua scripts (executed via `EVAL`/`EVALSHA`) implement race-condition-free counter operations. Common data structures: `INCR`+`EXPIRE` (fixed window), sorted sets with `ZADD`/`ZRANGEBYSCORE` (sliding window log), and `INCRBY`+`PEXPIREAT` (token bucket). Any standards-compliant RLaaS should document its Redis compatibility requirements.

### Security & Authentication Standards

**OWASP API Security Top 10 — API4: Unrestricted Resource Consumption (2023)**
- URL: https://owasp.org/API-Security/editions/2023/en/0xa4-unrestricted-resource-consumption/
- (Previously API4:2019 "Lack of Resources & Rate Limiting") Mandates that APIs enforce limits on request rate, payload sizes, and resource consumption to prevent DoS, brute force, and enumeration attacks. OWASP recommends returning 429 with a limit count and reset time, and applying stricter limits on sensitive endpoints (login, OTP, password reset).

**ISO/IEC 27001:2022 — Information Security Management Systems**
- URL: https://www.iso.org/standard/27001
- Annex A 8.20 (Network Security) and Annex A 8.14 (Redundancy) require organisations to implement technical controls including rate limiting and DDoS mitigation as part of their ISMS. A RLaaS product can be positioned as a compliance-enabling control under ISO 27001.

**OAuth 2.0 (RFC 6749) and OpenID Connect**
- URL: https://datatracker.ietf.org/doc/html/rfc6749
- Standard for protecting management APIs of the RLaaS platform itself. Rate limiting rules applied per-consumer should tie into OAuth 2.0 identity tokens or API keys. NIST guidance recommends combining MFA, rate limiting, and OAuth 2.0 to protect against credential stuffing.

**NIST Special Publication 800-53 (Rev. 5) — Security and Privacy Controls**
- URL: https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final
- Control SC-5 (Denial of Service Protection) and SI-10 (Information Input Validation) are directly addressed by rate limiting. Relevant for enterprise and government market positioning.

---

## Similar Products — Developer Documentation & APIs

### Cloudflare Rate Limiting (WAF Rules + Workers Binding)

- **Description:** Enterprise-grade rate limiting available both as WAF rules (no-code) and as a Workers runtime binding (code-level). Workers Rate Limiting reached GA in September 2025. Supports per-IP, per-user, and custom key dimensions.
- **API Documentation:** https://developers.cloudflare.com/waf/rate-limiting-rules/ (WAF) · https://developers.cloudflare.com/workers/runtime-apis/bindings/rate-limit/ (Workers)
- **SDKs/Libraries:** Cloudflare Workers SDK (JavaScript/TypeScript); Wrangler CLI
- **Developer Guide:** https://developers.cloudflare.com/waf/rate-limiting-rules/best-practices/
- **Standards:** REST/JSON configuration API; Workers uses JavaScript binding API (not HTTP); WAF rules use Cloudflare Ruleset Engine.
- **Authentication:** API Token (scoped), OAuth via Cloudflare dashboard

### Kong Gateway Rate Limiting Plugin

- **Description:** Open-source and enterprise API gateway with a native Rate Limiting plugin (local, cluster, or Redis-backed policy) and an advanced version with sliding-window and consumer-group support. Supports per-second, per-minute, per-hour, per-day, per-month, per-year limits.
- **API Documentation:** https://developer.konghq.com/plugins/rate-limiting/ · https://developer.konghq.com/plugins/rate-limiting-advanced/
- **SDKs/Libraries:** Kong Admin REST API; decK (declarative config); Terraform provider
- **Developer Guide:** https://developer.konghq.com/gateway/rate-limiting/
- **Standards:** REST/JSON; OpenAPI-compatible; returns `X-RateLimit-Limit-*` and `X-RateLimit-Remaining-*` headers; HTTP 429 on breach
- **Authentication:** Admin API key; Kong's own consumer auth plugins (key-auth, JWT, OAuth 2.0)

### Tyk API Gateway

- **Description:** Open-source Go-based API gateway with multiple built-in rate limiting algorithms: Distributed (token bucket), Redis sliding-window log, and Fixed window. Supports per-key, per-API, and global limits. OpenAPI import supported.
- **API Documentation:** https://tyk.io/docs/api-management/rate-limit
- **SDKs/Libraries:** Tyk Gateway REST API; Tyk Dashboard API; Tyk Operator (Kubernetes CRDs)
- **Developer Guide:** https://tyk.io/learning-center/api-rate-limiting/
- **Standards:** REST/JSON; OpenAPI 2.x and 3.0.1 import; `x-tyk-api-gateway` OAS extension for rate limit middleware configuration; HTTP 429 response
- **Authentication:** API key (x-tyk-authorization); optional OAuth 2.0 and JWT

### Upstash Ratelimit (Serverless)

- **Description:** Serverless-native rate limiting library built on Upstash Redis REST API. Available as `@upstash/ratelimit` (TypeScript/JavaScript) and `upstash-ratelimit` (Python). Designed for Vercel, Cloudflare Workers, Deno, Fastly, and Netlify edge runtimes with no persistent connection requirement.
- **API Documentation:** https://upstash.com/docs/redis/sdks/ratelimit-ts/overview
- **SDKs/Libraries:** `@upstash/ratelimit` (npm) · `upstash-ratelimit` (PyPI) · built on `@upstash/redis`
- **Developer Guide:** https://upstash.com/blog/upstash-ratelimit
- **Standards:** HTTP REST (no persistent TCP); supports sliding window, fixed window, and token bucket algorithms; multi-region Redis for low latency
- **Authentication:** Upstash Redis REST token (environment variable)

### Arcjet

- **Description:** Developer-security-as-a-service SDK. Embeds rate limiting (plus bot detection, PII shield, prompt injection defence) directly in application code without requiring separate infrastructure. GA for JS frameworks (Next.js, Fastify, Nuxt, Astro, React Router); Python support incoming (2026).
- **API Documentation:** https://docs.arcjet.com/rate-limiting/concepts/ · https://docs.arcjet.com/rate-limiting
- **SDKs/Libraries:** `@arcjet/next`, `@arcjet/node`, `@arcjet/bun` (npm); Python SDK planned
- **Developer Guide:** https://docs.arcjet.com/rate-limiting/quick-start
- **Standards:** No separate infrastructure required; supports token bucket, fixed window, and sliding window; all state held in Arcjet's cloud API (~20–30ms overhead)
- **Authentication:** Arcjet site key (environment variable); per-user limits keyed on arbitrary identifiers

### Envoy Rate Limit Service (Reference Implementation)

- **Description:** Open-source Go/gRPC service by Envoy Proxy that implements the Envoy Global Rate Limit gRPC API. Uses Redis as a backend. Intended for use in service meshes (Envoy, Istio, Linkerd) where sidecars delegate quota decisions to this service.
- **API Documentation:** https://github.com/envoyproxy/ratelimit · https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/other_features/global_rate_limiting
- **SDKs/Libraries:** gRPC (Go, any language with generated stubs from the proto); Helm chart for Kubernetes
- **Developer Guide:** https://istio.io/latest/docs/tasks/policy-enforcement/rate-limit/
- **Standards:** gRPC/protobuf (Envoy RLS proto); RESOURCE_EXHAUSTED status on breach; Redis backend; configurable descriptor-based matching
- **Authentication:** mTLS within service mesh; no standalone auth

### AWS API Gateway Throttling

- **Description:** Built-in throttling for REST and HTTP APIs on AWS API Gateway using the token bucket algorithm. Account-level default: 10,000 RPS burst 5,000. Configurable at account, stage, and per-client (usage plan) levels. Returns HTTP 429.
- **API Documentation:** https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-request-throttling.html
- **SDKs/Libraries:** AWS SDK (all languages); AWS CLI; AWS CloudFormation / CDK / Terraform
- **Developer Guide:** https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-throttling.html
- **Standards:** REST/JSON management API; token bucket algorithm; HTTP 429 response; CloudWatch metrics for monitoring
- **Authentication:** AWS IAM (SigV4); API keys for usage plan association

### Unkey

- **Description:** Open-source developer platform for API key management with integrated per-key and per-IP rate limiting using sliding window, fixed window, and token bucket. Self-hostable; also available as a managed service. No credit card required for free tier.
- **API Documentation:** https://www.unkey.com/docs
- **SDKs/Libraries:** `@unkey/ratelimit` (npm/TypeScript); REST API; Next.js quickstart
- **Developer Guide:** https://www.unkey.com/docs/quickstart/ratelimiting/nextjs
- **Standards:** REST/JSON; consistent hashing for distributed counters; HTTP 429 on breach; OpenAPI-documented management API
- **Authentication:** Unkey root key (API key); per-consumer scoped keys

---

## Notes

**Header naming fragmentation:** The IETF draft consolidates headers into `RateLimit` and `RateLimit-Policy`, but many existing products still use the older `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset` naming convention (popularised by GitHub and Twitter). The draft explicitly targets this inconsistency. A new RLaaS product should adopt the IETF draft format while documenting compatibility shims for legacy clients.

**Algorithm choice vs. consistency:** In distributed deployments, strict sliding-window enforcement requires strong consistency (CP), which conflicts with low latency. Most production systems use eventual consistency (AP) and accept a small over-limit window. There is no formal standard governing this tradeoff; each platform documents its own guarantees.

**gRPC RLS Protocol:** The Envoy RLS proto/gRPC interface (https://github.com/envoyproxy/ratelimit) is emerging as a de facto standard for service-mesh-integrated rate limiting, but has not been standardised by IETF or another body.

**OpenAPI gap:** There is no official OpenAPI extension for rate limiting metadata as of 2026. The community discussion (https://github.com/OAI/OpenAPI-Specification/issues/1539) has proposed `x-rateLimit` extensions, but no consensus standard exists. A RLaaS product could contribute to this gap.

**OWASP Top 10 API4 (2023)** has renamed the risk from "Lack of Resources & Rate Limiting" to "Unrestricted Resource Consumption", broadening scope to include payload size, query depth, and execution time limits — all natural extensions of a RLaaS product beyond simple request-count throttling.

# Roadmap & Status

> Back to [README](../README.md). Replaces the old root `plan.md` + `todo.md`.
> Last reconciled: 2026-11-29 against `develop` (through PR #159).

## Where the project is

The original 10-week plan (backend, React + Angular MFEs, testing, k8s/Helm,
CI/CD, observability) is done, plus a post-plan wave: GraphQL BFF, Returns/RMA
saga, transactional outbox, real-time inventory SSE, recommendation and review
services. Hardening (PRs #95–#159) closed the purchase flow end to end:
authenticated and guest checkout, Stripe Elements payments with webhook
settlement, server-authoritative cart sync, JWT identity binding and IDOR fixes,
DB connection budget, KEDA/HPA autoscaling, and a cross-MFE toast system.

**Production has never been deployed** — no release tag has been cut (issue #50).
Deployment steps and known infra gaps are in [DEPLOYMENT.md](DEPLOYMENT.md).

Architecture rationale (gRPC vs REST, virtual threads, database choices, MFE
split) lives in [ARCHITECTURE.md](ARCHITECTURE.md); the longer-term scaling
roadmap in [SCALING_AND_IMPROVEMENTS.md](SCALING_AND_IMPROVEMENTS.md).

## Open PRs

- [ ] #112 — replica safety for scheduled jobs (outbox SKIP LOCKED, scheduler pool, ShedLock, order-service Flyway + `ddl-auto: validate`). Gate before running order/promotion with >1 replica. Needs a Testcontainers Postgres boot of the full Flyway chain before merge.
- [ ] #116 — align `orders_archive` to `postal_code` so the archival job can run (stacked on #112).

## Open issues

- [ ] #46 — mutation testing, Edge/mobile browser coverage
- [ ] #47 — service worker, Lighthouse targets
- [ ] #49 — user manual, C4 diagrams, demo videos
- [ ] #50 — first production deployment + release tag

## Backlog

### Correctness (P2)
- [ ] Checkout UI tax/shipping constants disagree with the server (`OrderReview.tsx`: 10% / $5 flat vs server 8% / $5.99) — every displayed quote is wrong.
- [ ] user-service has no preferences endpoint; the preferences page has nothing to persist to.
- [ ] shell-app `PaginatedResponse<T>` phantom `page`-vs-`number` field; product-catalog-mfe `getFeaturedProducts` must unwrap the Page envelope.
- [ ] Real-Auth0 accessor race: checkout-mfe reads `window.__getAuthUserId` before the shell installs it (mock path fixed in #111).

### Security
- [ ] **Do first:** rotate the product-service MySQL password — it was quoted in plaintext in docs and remains in public git history; decide whether to purge history.
- [ ] promotion-service `/validate` is public, blunted only by the gateway per-IP rate limit — consider a stricter limit or captcha (`/apply` already requires a service credential).
- [ ] Swagger UI forces `script-src 'unsafe-eval'` in the CSP — disable Swagger UI in prod and tighten `script-src`.
- [ ] order-service opaque-id enumeration: normalize 403→404 for non-admin callers on `GET /orders/number/{n}` and `GET /returns/{rmaId}`.
- [ ] product-service internal-caller scopes for legitimate service-to-service stock PATCHes now that #114 requires `SCOPE_admin`.
- [ ] Add `NVD_API_KEY` repo secret so the OWASP dependency-check CVSS≥7 gate in `quality.yml` actually runs; triage CVEs.
- [ ] Re-run OWASP ZAP baseline against staging with `SECURITY_ENABLED=true` ([SECURITY_SCAN.md](SECURITY_SCAN.md)).
- [ ] Configure Kafka broker ACLs so only order/payment services can write `order.created`, `payment.completed`, `order.shipped`.
- [ ] Dev Redis runs without a password (`docker-compose.yml`); gateway logs `org.springframework.security` at DEBUG — lower in prod profile.

### Operations
- [ ] No Alertmanager deployed anywhere (`config/alertmanager/alertmanager.yml` is orphaned) — the SLO alerts page no one.
- [ ] `GATEWAY_TRUSTED_PROXIES` missing from `production.env.example`.
- [ ] Infra drift: ESO secrets / certificate / quotas hardcode `namespace: ecommerce` vs workloads in `ecommerce-staging`/`ecommerce-prod` ([DEPLOYMENT.md](DEPLOYMENT.md)).
- [ ] Infra SPOFs: single Zipkin + single-node Elasticsearch in prod compose.
- [ ] Connection budget: add a rolling-deploy surge term ([db-connection-budget.md](db-connection-budget.md)).

### Build
- [ ] Service-tier Dockerfiles are not hermetic: 10 service Dockerfiles miss `common-logging` — apply the #97/#98 pattern, then flip the #117 drift guard to enforce.
- [ ] shell-app prod build hardcodes federation remotes (`localhost:5001-5005`) and sets `minify: false`.
- [ ] Coverage is not gated: add a JaCoCo `check` rule (root `pom.xml`) and vitest `coverage.thresholds` to enforce the 80% target.
- [ ] order-service `OrderNumberGeneratorService.generateOrderNumber()` is `synchronized` (pins virtual threads) — switch to `ReentrantLock` or a DB sequence.
- [ ] common-logging umbrella `<logger name="com.ecommerce">` is ineffective; DRY the prod-logging fragment copies.

### Verification (needs Docker / staging)
- [ ] Testcontainers suites skipped in #109/#112/#113/#116; docker-build the fixed Dockerfiles.
- [ ] Full Playwright run with `VITE_AUTH_MODE=mock` and backends up.
- [ ] k6 run against staging vs the 1000-concurrent-user target; validate pool sizes and autoscaling ceilings.
- [ ] Chaos experiments staging sign-off before flipping `dryRun=false`.

### Later / optional
- Partial (line-level) refunds, audit trail, SSR/SEO storefront, reporting/reconciliation dashboard, i18n completeness.
- Scaling items from [SCALING_AND_IMPROVEMENTS.md](SCALING_AND_IMPROVEMENTS.md): StructuredTaskScope fan-out, Debezium CDC outbox, SLOs/error budgets, read replicas, CDN.
- Migrate feature flags to Unleash once active flags exceed ~10 ([FEATURE_FLAGS.md](FEATURE_FLAGS.md)).
- Frontend polish (dark mode, reduced motion, micro-interactions) per [frontend-design-brief.md](frontend-design-brief.md).

## Performance targets

Referenced by `integration-tests/` (JMeter + `PerformanceTest`) and `performance-tests/k6/`.

| Area | Target |
|------|--------|
| API response time | p95 < 200 ms |
| gRPC call latency | p95 < 50 ms |
| Frontend initial load | < 3 s, Lighthouse > 90 |
| Concurrency | 1000+ concurrent users |
| Throughput | 100+ orders/min |
| Catalog size | 10,000+ products |
| Coverage | > 80% (target, not yet gated in CI) |
| Availability | 99.9% |
| Accessibility | WCAG 2.1 AA |

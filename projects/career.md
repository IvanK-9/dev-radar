# Career log (sanitized)
<!-- What I shipped, what I can do, what to improve. No names of company, services, people, tickets. -->

## Shipped (Nov–Dec 2026)
- Per-request access log for back-office write requests: servlet filter after the security chain, structured key/value logging, internal user ID only; unit + integration tests; scope agreed with the lead in writing. (Access-Trace)
- New restricted staff role: excluded from auto-assignment, read-only pages plus two actions, enforced on server and UI. (Quiet-Booker)
- Fixed two swapped endpoints in a shared API contract, in both services, released together. (Mirror-Swap)
- Fixed a reuse rule that compared with the oldest record instead of the latest. (Latest-Pointer)
- Blocked login for deactivated users (DB flag, 401 on next request). (Closed-Door)
- External contact lookup by external ID instead of email. (Twin-Contact, in review)

## Analysis and proposals
- Read-only audit of a large Spring service: 45 findings, matched against the existing backlog.
- Error mapping: catch-all handler turned expected 4xx into 500; checked impact on two frontends before proposing a fix.
- Bank payment reference: format options with check digits, rollout order across three services.
- Correlation ID concept for a multi-service payment flow (business-operation ID vs trace ID, doubles as idempotency key).
- Research of an underspecified notification ticket: flow map, three readings, numbered questions.
- Reviewed a lead's PRs; spotted two parallel PRs rewriting the same class.

## Process and tooling I built
- Two-contour review: independent second-opinion reviewer before the main review.
- Own ticket-grill and PR-grill agent skills; coding agent limited to read-only git.
- Local E2E stand for microservices: Docker, WireMock mocks, stubs, scripted checks.
- This learning log + reusable ticket checklist.

## Skills
- Java 21, Spring Boot, Spring Security (filter chain), JPA/Hibernate, PostgreSQL, Liquibase, QueryDSL
- OpenAPI contract-first, JUnit 5, Testcontainers, domain events, transactional outbox, external REST integrations
- Logging: SLF4J, MDC, structured cloud logs; basics of a serverless container platform
- Reading a Next.js/React frontend to check client impact
- Writing proposals and decision questions in English; data minimisation in logs and emails

## To improve
- Write more code by hand (lead's advice); fewer agent-written changes.
- Quick recall under questions: where IDs are created, filter order, exception flow.
- Lending domain: applications, offers, debt recovery, agent work.

## Next
- A hand-coded task from the lead.
- Finish the correlation ID write-up / short presentation.
- Learning session on the request path and logging.

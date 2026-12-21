# Work Log
<!-- One entry per finished ticket, newest first. Structure only: no names of company, services, repos, people, tickets, hosts or data. Sensitive names -> XXX. -->

## 2026-12-14 · Research an underspecified notification ticket
- **Problem:** A ticket with only a title ("email a staff member when a record waits for a second party") and no description. Goal: map the existing flow and turn the ambiguity into questions before taking it.
- **Flow:** back-office UI → PATCH → service sets a waiting flag, resets a related status, publishes domain events → after commit, async listeners sync contact lists in an external email-marketing service, whose automations email the customer. Every app-sent email goes to the customer (outbox task → provider template) or to one fixed shared inbox; none goes to a staff user. The record's owner is a nullable many-to-one to the staff user (round-robin or set by booking); the staff email comes from the identity-provider token at first login.
- **Patterns:** Domain events, Transactional event listener (after commit), Outbox task with retry, Template-based notifications, Options table (trigger / recipient / channel / size / risks) before code.
- **Stack:** Java 21, Spring Boot, Spring events, JPA, OpenAPI, external email REST API.
- **Difficulties:** Three readings barely overlap in code (notify on entry, notify on exit, route customer replies to the owner). The flag is cleared only by hand, so "exit" has no event. A known open issue (a self-service save auto-rejects the reset status) collides with the exit reading. The shared notification variables auto-attach full customer data, national ID included, so reusing that path for a staff email would leak it.
- **Learned:** For an empty ticket, deliver a map, options and numbered questions, not code. Check who the existing pipeline can send to before promising a new recipient. Check what a generic "variables" object serializes into an external call.
- **Open:** questions drafted for the lead; code not started; a committed secret in config noticed, to raise privately.

## 2026-12-07 · Per-request access log with the authenticated user
- **Problem:** Logs could not answer "which user called which endpoint": platform request logs had no user, the app logged no user ID, and the DB kept no audit trail.
- **Flow:** request → security filter chain (authentication) → access-log servlet filter registered after it → controller → global exception handler → the filter writes one structured line (user ID, method, path template, status, duration); the user ID also goes into the MDC for the request.
- **Patterns:** Servlet filter after the security chain, Structured key/value logging, MDC correlation, Data minimisation in logs, Proposal before code (scope agreed in writing), Spin-off ticket for an out-of-scope bug.
- **Stack:** Java 21, Spring Boot, Spring Security, SLF4J/Logback, Spring Cloud GCP logging, JUnit 5.
- **Difficulties:** Requests rejected by the security chain never reach a filter placed after it; the usual "current user" helper throws on anonymous paths, so the user is read from the security context directly; scope changed after review (write methods only, lower log level); a test showed unknown paths return 500, which became a separate ticket.
- **Learned:** A filter's position in the chain decides what it can see. Log an internal ID only, never the body, token or query string (it can carry personal data). Write the proposal and open questions in the ticket before coding, and put newly found bugs in their own ticket instead of widening scope.
- **Open:** verify the user field in dev logs after deploy; log retention and who may read the logs are not decided.

## 2026-12-04 · Review a lead's PR: domain events synced to an email service
- **Problem:** Read a colleague's change that keeps a customer in an external email-marketing list while a record waits for a second party, and takes the customer out of reminder lists. A parallel open PR by the same author rewrote the same listener class, so the two changes no longer fit together.
- **Flow:** back-office UI → PATCH on the backend → service sets a flag, resets a related status, publishes two domain events → after commit, async listeners → find the external contact → compute lists to add and remove → external REST API.
- **Patterns:** Domain events, After-commit async listener, State-based handler (read current state, not the event payload), Delta list sync over a set of managed lists, Transactional outbox (exists in the project, not used here), Idempotent handlers.
- **Stack:** Java 21, Spring Boot, Spring application events, JPA/Hibernate, PostgreSQL, external REST API, MkDocs.
- **Difficulties:** Telling the PR's own changes from older code in the same file; the "already fixed" version lived in another open PR, not in the one under review; mapping a diff anchor to a file; verifying a docs page about my own role ticket against method-level guards in code.
- **Learned:** A boxed Boolean in an entity plus a nullable column means an NPE on unboxing; prefer a primitive and NOT NULL. Before reviewing or rebasing, list other open PRs touching the same files. An in-memory async after-commit listener loses work on a restart or a failed call; the project's own rules require an outbox. A backend that accepts only an exact payload needs a check of what the frontend really sends.

## 2026-12-03 · Build a local end-to-end test stand for microservices
- **Problem:** A permission change had to be verified end to end across two web apps and several backend services, but there was no local environment; two downstream services were not accessible, and external partner integrations must never be called from a dev machine.
- **Flow:** customer web app + back-office web app → main backend → (lookup service in mock mode, rules service with a test profile, accounting service) + HTTP stubs for the two unavailable services; one Postgres container per service; the role of the single local dev user switched in the DB; scripted HTTP checks per role.
- **Patterns:** Service virtualization (HTTP stubs with a request journal), Mock providers behind a config flag, Deterministic mock profiles per test ID, Test data from an official public test-ID list, Local-only files via git exclude, Run configurations as files, Scripted acceptance checks.
- **Stack:** Docker, Docker Compose, WireMock, PostgreSQL, Liquibase, Spring Boot, Maven, OpenAPI Generator, Lombok, IntelliJ IDEA, Next.js, PowerShell.
- **Difficulties:** Port collisions between per-service DB containers; generated sources not produced by the IDE build; an older OpenAPI generator failing on a 3.1 spec with a Windows path; a wrong JDK in one project breaking Lombok; an existing mock returned data that overwrote another provider's data; a rule rejected a test person (wrong test ID picked); a cookie-consent blocker hid an embedded iframe; a script bug sent every request as GET; one page still fails locally (open).
- **Learned:** Read the business rules before choosing test data. A mock must return only what the real provider returns, or later merges overwrite good data. When annotation processing fails, check the IDE project SDK first. Look at a test script's raw output before trusting its result codes. Keep local-only files out of git with .git/info/exclude and keep a patch copy of local code changes.

## 2026-12-02 · Restrict financial write operations to the top staff role
- **Problem:** Right after a restricted staff role was added, the lead decided that every operation that changes financial balances must be allowed only to the highest staff role, not to the regular one. Some of these endpoints were guarded by a deny rule for one role, others had no guard at all.
- **Flow:** back-office UI (one control became top-role-only) → backend REST API (method-level authorization on about a dozen write endpoints across several controllers) → downstream services. Separate review session: diff → checklist against the spec → fixes (docs only) → quality gate → status.
- **Patterns:** Allow-list for high-risk operations (switch from a deny rule), Method-level authorization, Defense in depth, Review in a separate session with fresh context, Spec-first (rule + acceptance criteria), Decision log, Open-question register.
- **Stack:** Java 21, Spring Boot, Spring Security, JUnit 5, Mockito, Testcontainers; Next.js, React, TypeScript.
- **Difficulties:** Listing every mutating operation from the API contract and comparing it with the guards; keeping one group of operations deliberately unchanged; switching deny → allow changes the result for a user who holds two roles; the quality gate was red for pre-existing reasons and for CRLF line endings on a Windows checkout (hash checks); the sandbox shell could not sync git (no credentials).
- **Learned:** Derive the list of protected operations from the contract (all mutating operations) and diff it against the guards, never from memory. Moving from deny to allow changes semantics for multi-role users, so write that down as a decision. A skipped step or a pre-existing failure means "gate not complete", never green.
- **Open risks (verify before closing):** (1) the only visible change takes away a control the regular staff role may use daily; the lead approved it, the people who use it were not asked. (2) A test-only action (forcing a result on mock payments) is now top-role-only, which can block QA on test environments if testers work with the regular role.

## 2026-11-30 · Fix swapped endpoints in a shared API contract
- **Problem:** In a contract-first API between two services, two write endpoints had their operations swapped in both copies of the spec. The two errors cancelled out, so it worked by accident, but any direct caller would trigger the opposite operation.
- **Flow:** back-office UI → service A (REST) → generated client → service B (REST) → domain manager → DB write of a transaction type.
- **Patterns:** Contract-first API with code generation, Shared contract copies, Test-first bug reproduction, Lockstep release of two services.
- **Stack:** Java 21, Spring Boot, OpenAPI Generator, JUnit 5, Testcontainers, Docker.
- **Difficulties:** Spotting a bug hidden by its mirror bug; release order, since deploying either service alone inverts behaviour; local build issues (codegen failing on an OpenAPI 3.1 spec on Windows, Testcontainers needing a Docker API version override), solved by running tests in a Linux container.
- **Learned:** Test each URL by the stored outcome, not by a 200; keep contract copies byte-identical; plan deploy and rollback of coupled services as one unit.

## 2026-11-30 · Dedup rule compared against the wrong record
- **Problem:** A rule meant to reuse a customer's recent record instead of creating a new one compared against a pointer that was set once and never updated, so it always checked the oldest record. Repeat submissions created duplicates, also downstream in an external integration.
- **Flow:** several entry points (public site, partner landing, back office) → one application service → lookup of the customer's records → reuse or create → DB; side effect to an external integration.
- **Patterns:** Single entry-point service, Denormalized pointer, One-off data backfill, Scenario-based integration tests.
- **Stack:** Java 21, Spring Boot, JPA/Hibernate, PostgreSQL, JUnit 5.
- **Difficulties:** Sizing the impact with SQL on a database copy; business ambiguity about which record counts as "main" (needed stakeholder decisions); an edge case where two parties swap roles and one keeps a stale pointer.
- **Learned:** A "set only if empty" write silently turns a "latest" pointer into a "first" one; tests that stop at the second record hide bugs on the third; agree on what a field means with the business before backfilling it.

## 2026-11-30 · Add a restricted staff role across backend and back office
- **Problem:** A new internal staff role was needed: based on an existing role, it books meetings on behalf of colleagues but must never receive work automatically, has read-only access to one record page and only two specific actions on another.
- **Flow:** back-office UI (role-gated components) → backend REST API (method-level authorization) → DB (role row via migration). Automatic assignment: event → candidate query over user calendars → reservation under a pessimistic lock; booking for a colleague → event created in the colleague's calendar.
- **Patterns:** RBAC, Deny-list for a new restrictive role (existing roles untouched), Defense in depth (UI hiding + server-side 403), Reusable query predicate, Subquery instead of join under SELECT … FOR UPDATE, API-first contract change, Runbook instead of a data migration for user-specific data, Two-contour review (independent second opinion via read-only export).
- **Stack:** Java 21, Spring Boot, Spring Security, JPA/Hibernate, QueryDSL, Liquibase, PostgreSQL, OpenAPI, JUnit 5, Mockito, Testcontainers; Next.js, React, TypeScript.
- **Difficulties:** Finding every path that hands out work (two independent paths, one ignored roles entirely); UI actions that were hidden but still reachable through the API; a UI guard that rendered a "not authorized" text instead of nothing; test users colliding on a unique constraint; Windows tooling (JAVA_HOME, a build script with a Unix-only command separator); a git index lock left by a sandboxed shell; in review, one mutating endpoint was still open to the role and only showed up when reading the frontend's API calls; a new unit test failed because the mock skipped a precondition of the algorithm; after merging main, sequential IDs in docs collided and git merged them silently.
- **Learned:** Map all assignment paths before adding an exclusion. For a restrictive role, deny for that role instead of narrowing allow-lists, so other roles cannot change by accident, and enforce every hidden action on the server too. Generate unique test data per test. List the endpoints a role can reach from what the UI actually calls, not from the spec. Base an exclusion on the role itself, not on a manual ops step having removed another role. Git merges text, not meaning: after a merge, check sequential IDs (migrations, bug/question numbers) and regenerate generated files instead of resolving them by hand. Keep "available" and "eligible for auto-assignment" as separate concepts, so excluding one role does not change availability for others.

## 2026-11-26 · Block login for a deactivated user
- **Problem:** An internal back-office app needed a way to deactivate a user so that access is blocked on the next request; deleting the user was not an option because unknown users are auto-created on login.
- **Flow:** SSO reverse proxy → signed JWT in a request header → resource-server filter → JWT converter → auth service (load user → active check → profile sync) → DB; rejected user → authentication exception → 401 from the entry point.
- **Patterns:** Soft deactivation flag, guard clause before side effects, stateless authentication, rollback on exception, filter-level test with real framework components.
- **Stack:** Java 21, Spring Boot 3, Spring Security (OAuth2 resource server), Google Cloud IAP, Liquibase, PostgreSQL, JUnit 5, Testcontainers, Mockito.
- **Difficulties:** Proving the user row stays unchanged and no external call is made; testing the HTTP status without the cloud profile; noticing that production reads the token from a proxy header, not `Authorization`; migration ID counters colliding across parallel branches; a feature branch whose upstream pointed at main.
- **Learned:** Put the check before any write or side effect, inside the same transaction; read which token resolver the auto-configuration really registers before writing a security test; a block in the app's DB does not remove access at the proxy layer.

## 2026-12-14 · Bring a reviewed branch up to date without rewriting history
- **Problem:** A feature branch under review was behind main; a rebase was done locally, but the team rules forbid any force push, so the rebased branch could not be pushed.
- **Flow:** reset to the remote branch → merge main → resolve conflicts (docs only) → renumber colliding question and bug ids → separate review session → CI.
- **Patterns:** Merge instead of rebase for shared branches, Fresh-context review, Generated files regenerated instead of hand-merged.
- **Stack:** Git, Maven, Java 21, Spring Boot, cloud CI, Testcontainers.
- **Difficulties:** `git rebase` without arguments targets the upstream (the remote copy of the same branch), not main; sequential ids taken in main were merged silently; local test failures came from CRLF snapshots and a private image registry, and one CI run failed on a container start that passed on re-run.
- **Learned:** Read the repository's agent and git rules before proposing history rewrites; after a merge, check sequential ids and regenerate generated files; separate environment failures from code failures before reacting.

## 2026-12-21 · Research: one id for a whole business operation
- **Problem:** Trace one business operation across several services when one hop is an hourly batch pull, where the trace id breaks.
- **Flow:** back office → synchronous call to the payments service → hourly batch pull by the accounting service.
- **Patterns:** Correlation id carried in data, Per-item MDC in batch jobs, Event journal for audit, Standard tracing with span links.
- **Stack:** Java 21, Spring Boot, SLF4J/MDC, cloud logging, OpenTelemetry (studied).
- **Difficulties:** Choosing where the id is born; telling diagnostic tracing apart from a durable business record.
- **Learned:** An id belongs to the operation, not to an entity; on async hops it must travel in the data; logs expire, so anything needed for long investigations goes to the database.

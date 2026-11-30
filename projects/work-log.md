# Work Log
<!-- One entry per finished ticket, newest first. Structure only: no names of company, services, repos, people, tickets, hosts or data. Sensitive names -> XXX. -->

## 2026-11-30 · Add a restricted staff role across backend and back office
- **Problem:** A new internal staff role was needed: based on an existing role, it books meetings on behalf of colleagues but must never receive work automatically, has read-only access to one record page and only two specific actions on another.
- **Flow:** back-office UI (role-gated components) → backend REST API (method-level authorization) → DB (role row via migration). Automatic assignment: event → candidate query over user calendars → reservation under a pessimistic lock; booking for a colleague → event created in the colleague's calendar.
- **Patterns:** RBAC, Deny-list for a new restrictive role (existing roles untouched), Defense in depth (UI hiding + server-side 403), Reusable query predicate, Subquery instead of join under SELECT … FOR UPDATE, API-first contract change, Runbook instead of a data migration for user-specific data, Two-contour review (independent second opinion via read-only export).
- **Stack:** Java 21, Spring Boot, Spring Security, JPA/Hibernate, QueryDSL, Liquibase, PostgreSQL, OpenAPI, JUnit 5, Mockito, Testcontainers; Next.js, React, TypeScript.
- **Difficulties:** Finding every path that hands out work (two independent paths, one ignored roles entirely); UI actions that were hidden but still reachable through the API; a UI guard that rendered a "not authorized" text instead of nothing; test users colliding on a unique constraint; Windows tooling (JAVA_HOME, a build script with a Unix-only command separator); a git index lock left by a sandboxed shell.
- **Learned:** Map all assignment paths before adding an exclusion. For a restrictive role, deny for that role instead of narrowing allow-lists, so other roles cannot change by accident, and enforce every hidden action on the server too. Generate unique test data per test.

## 2026-11-29 · Fix swapped routes in a duplicated API contract
- **Problem:** Two services each kept their own copy of a shared OpenAPI contract. In both copies two endpoints had their operations swapped, so each path triggered the other operation. Because both copies were wrong in the same way, the generated client and server cancelled each other out and production behaved correctly, but any direct caller of the paths (a new client, a manual API call, a fix to only one copy) would trigger the opposite action. No test checked which path triggers which operation.
- **Flow:** admin UI → service A (REST) → generated HTTP client → service B (contract-first, generated controller interfaces) → domain layer → DB record of the operation type.
- **Patterns:** Contract-first API with code generation, Contract drift between copies, Test-first bug reproduction, Lockstep (coordinated) release, Freeze window, Rollback plan.
- **Stack:** Java, Spring Boot, OpenAPI Generator, JUnit 5, Testcontainers, Docker, CI.
- **Difficulties:** Seeing a bug that is invisible because two errors cancel out; designing a release where neither deploy order inverts operations; local tooling: the code generator failed on an OpenAPI 3.1 spec on Windows, and Testcontainers needed an API-version setting with a newer Docker Engine, so tests ran in a Linux container.
- **Learned:** Two copies of a contract are two places to be wrong: keep them byte-equal (or generate from one source) and test path → operation → stored effect. A fix to a cross-service contract needs a release plan: deploy both sides together in a freeze window, or add a temporary compatible step. Write the failing test first: it proves the bug and guards the fix.

## 2026-11-26 · Block login for a deactivated user
- **Problem:** An internal back-office app needed a way to deactivate a user so that access is blocked on the next request; deleting the user was not an option because unknown users are auto-created on login.
- **Flow:** SSO reverse proxy → signed JWT in a request header → resource-server filter → JWT converter → auth service (load user → active check → profile sync) → DB; rejected user → authentication exception → 401 from the entry point.
- **Patterns:** Soft deactivation flag, guard clause before side effects, stateless authentication, rollback on exception, filter-level test with real framework components.
- **Stack:** Java 21, Spring Boot 3, Spring Security (OAuth2 resource server), Google Cloud IAP, Liquibase, PostgreSQL, JUnit 5, Testcontainers, Mockito.
- **Difficulties:** Proving the user row stays unchanged and no external call is made; testing the HTTP status without the cloud profile; noticing that production reads the token from a proxy header, not `Authorization`; migration ID counters colliding across parallel branches; a feature branch whose upstream pointed at main.
- **Learned:** Put the check before any write or side effect, inside the same transaction; read which token resolver the auto-configuration really registers before writing a security test; a block in the app's DB does not remove access at the proxy layer.

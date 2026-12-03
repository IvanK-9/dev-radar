# Work Log
<!-- One entry per finished ticket, newest first. Structure only: no names of company, services, repos, people, tickets, hosts or data. Sensitive names -> XXX. -->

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
- **Learned:** Map all assignment paths before adding an exclusion. For a restrictive role, deny for that role instead of narrowing allow-lists, so other roles cannot change by accident, and enforce every hidden action on the server too. Generate unique test data per test. List the endpoints a role can reach from what the UI actually calls, not from the spec. Base an exclusion on the role itself, not on a manual ops step having removed another role. Git merges text, not meaning: after a merge, check sequential IDs (migrations, bug/question numbers) and regenerate generated files instead of resolving them by hand.

## 2026-11-26 · Block login for a deactivated user
- **Problem:** An internal back-office app needed a way to deactivate a user so that access is blocked on the next request; deleting the user was not an option because unknown users are auto-created on login.
- **Flow:** SSO reverse proxy → signed JWT in a request header → resource-server filter → JWT converter → auth service (load user → active check → profile sync) → DB; rejected user → authentication exception → 401 from the entry point.
- **Patterns:** Soft deactivation flag, guard clause before side effects, stateless authentication, rollback on exception, filter-level test with real framework components.
- **Stack:** Java 21, Spring Boot 3, Spring Security (OAuth2 resource server), Google Cloud IAP, Liquibase, PostgreSQL, JUnit 5, Testcontainers, Mockito.
- **Difficulties:** Proving the user row stays unchanged and no external call is made; testing the HTTP status without the cloud profile; noticing that production reads the token from a proxy header, not `Authorization`; migration ID counters colliding across parallel branches; a feature branch whose upstream pointed at main.
- **Learned:** Put the check before any write or side effect, inside the same transaction; read which token resolver the auto-configuration really registers before writing a security test; a block in the app's DB does not remove access at the proxy layer.

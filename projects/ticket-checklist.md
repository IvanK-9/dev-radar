# Ticket checklist
<!-- Reusable questions from past tickets. Check every new ticket against them before review and before closing. Structure only: no names of company, services, people, tickets. -->

- [ ] Start of every ticket: after fetch, list rule changes since the last ticket (`git log origin/master --since="2 weeks ago" --oneline -- agent-rules AGENTS.md`) in every repository you will touch; read only the changed files, plus the Status section of AGENTS.md. (from 2026-12-04)
- [ ] Does a permission change take away something users can do today? → Ask the people who use it daily, not only the lead, and say it in the PR. (from 2026-12-02)
- [ ] Is a newly restricted action also used by testers on test environments (mock, force, debug actions)? → Check which role QA uses there before closing it. (from 2026-12-02)
- [ ] Before review or rebase: are there other open PRs touching the same files? Merge order decides who rewrites what. (from 2026-12-04)
- [ ] New or changed boolean/status field in an entity: primitive type + NOT NULL in the DB, or null-safe reads everywhere. (from 2026-12-04)
- [ ] Call to an external system triggered by a domain event: through the project's outbox, not an in-memory async listener; handler idempotent; permanent errors not retried. (from 2026-12-04)
- [ ] Backend accepts only an exact payload (whitelist by equality): check the real request the frontend sends. (from 2026-12-04)
- [ ] Changing an HTTP status or error mapping: which clients depend on today's codes (retry, autosave, error display)? Release them together if needed. (from 2026-12-07)
- [ ] Request or access logging: internal user ID only; never body, token, name, email or query string. (from 2026-12-07)
- [ ] New filter or interceptor: where does it sit relative to the security chain, and which requests never reach it? (from 2026-12-07)
- [ ] Ticket waiting on decisions: before restarting, re-read related tickets closed since you asked; the answers may already be there. (from 2026-12-07)
- [ ] Ticket with no description: before coding, list 2–3 readings (trigger, recipient, channel, size, risks) and post numbered questions to the lead. (from 2026-12-14)
- [ ] New kind of notification recipient (staff instead of customer): can the existing pipeline address it, and what does the shared variables object put into the payload automatically? (from 2026-12-14)
- [ ] Flag set by hand: who or what clears it, and is there an event for the exit? (from 2026-12-14)
- [ ] Secret spotted in committed config: tell the lead privately, never in the ticket or a log. (from 2026-12-14)

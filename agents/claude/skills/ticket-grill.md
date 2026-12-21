---
name: ticket-grill
description: Use when the user starts a the project's ticket and asks to grill it (/ticket-grill): one-question interview before the plan, answers split into me / the lead / the business owner, open ones become Q-NN.
disable-model-invocation: true
---

# Ticket grill (before the plan) — LOCAL TEST VERSION

Goal: before the plan is written to `specifications/logs/`, walk every decision the ticket needs with the user, one question at a time, so that nothing is decided silently by the agent. the user is an intern: many answers are not his to give. Every open answer ends with an owner, and the ones he can't decide become ready-to-send questions instead of guesses.

Talk to the user in Russian. Run only when the user asks: `/ticket-grill <tracker id or task ID>`. Optional `learn` (`/ticket-grill <id> learn`) allows the short learning search of step 2.2 without asking each time.

## 1. Gather silently (read only)
- tracker task, read-only: description, comments, linked PRs. Never change anything in tracker.
- In the repo: `specifications/product/source-tasks/<id>.md`, the task in `specifications/features/FEATURE_REGISTRY.yaml`, its spec via `SPEC_INDEX.md`, `specifications/questions/OPEN_QUESTIONS.md` (Open and Decisions), recent `specifications/logs/`, the relevant `agent-rules/rules/` (always 002, 003, 006, 010).
- Rule changes since the last ticket: `git log origin/master --since="2 weeks ago" --oneline -- agent-rules AGENTS.md`.
- If available: `~/dev-radar/projects/ticket-checklist.md` — each item becomes a candidate question.
- The code entry points the ticket touches: read enough to know every path into the behaviour (controllers, schedulers, listeners, other services).
- Other open PRs touching the same files (GitHub, read only). If `gh` is not installed, say so in the source list; do not guess.
- Paperwork check (rules 002, 003): does the task have a source-task file, a `FEATURE_REGISTRY.yaml` entry and a spec in `SPEC_INDEX.md`? If any is missing, say it first, before the decision tree, as "не заведено: …", and keep it as an item for the summary and step 5.

## 2. Context brief (before any question)
Goal: the user sees where this code comes from, how the industry usually solves this kind of problem, and the realistic options, before he answers anything. Facts first, opinions labelled.

### 2.1 History of this code (always)
- For each file the ticket will likely touch: `git log --follow --format='%h %ad %an %s' --date=short -- <file>` (last ~15), and `git log -L` or `git blame` on the key methods.
- From commit messages take task IDs (registry IDs, tracker IDs) and read those tasks (tracker read only), their logs in `specifications/logs/`, `BUGS.md` entries and `[Review …]` criteria in the registry.
- Answer: who changed this area and why; which bugs or review findings came back more than once; which decisions were made on purpose (ADR, `Q-NN` Decisions) and must not be undone by accident; what looks fragile.
- Keep it short: 5-10 lines, each with a commit hash or task ID.

### 2.2 Gaps and learning search (optional, never a source)
The sources for decisions are only the project's own: rules, specs, registry, ADRs, `Q-NN`, code and its history, tracker tasks, and answers from the lead or the business owner. The internet is not one of them.
- After 2.1, list the **gaps**: points where these sources give no answer (for example "how long must such logs be kept?", "what do lenders usually log about staff actions?").
- For each gap, first decide its owner as in the interview ([Антон] / [Каспер]); the gap goes into the interview and the summary as a question, whatever a search would say.
- Learning search only if the user said `learn` or says yes when offered ("поискать по этому пробелу для общего понимания?"). Then:
  - one or two short web searches per gap, generic queries only: no company, product, partner, repo, class, table, host or people names, no customer data, no code;
  - at most 3-5 lines per gap, with links, under the heading **«Для обучения (не источник решения)»**;
  - say what kind of text it is (regulation or standard, framework docs, someone's blog) and that it is a quick surface look, not research;
  - never use it as the recommended answer, as a "source" line in a question, in `Q-NN`, in specs or in the plan; never present it as how this company must do it.
- If web search is unavailable, say so in one line and skip it.

### 2.3 Options (always)
Three options, each in the same shape:
- **A. Минимальный:** smallest change that meets the acceptance criteria and the project rules.
- **B. Строгий / безопасный:** the most cautious version that the project's own rules and existing patterns support: server-side enforcement, idempotency, outbox for external calls, audit trail, data minimisation, explicit failure handling, tests for failure paths, rollback plan.
- **C. Новаторский:** a more modern or more ambitious approach (new pattern, library, platform feature), honestly labelled with its costs; built from what is already in the stack and the codebase, not from a web search.
For each: what changes (files or modules, rough size: S / M / L), risks, which project rules it satisfies or breaks (cite 002-018), what it needs from whom (the user / the lead / the business owner), and whether it fits into this ticket or needs its own.
Then one line: which option fits an intern's ticket by default, and why. The choice itself is a question in the interview (owner usually [Антон]; [Каспер] when it changes what customers or staff get).

### 2.4 Save and show
- Show the brief in chat, compact.
- Save it to `local/grill/<tracker id>-context.md` (the `local/` folder is git-excluded; create it if missing; CRLF), with the learning notes in their own section at the end. Never put the brief into `specifications/` or a commit unless the user asks.

## 3. Build the decision tree
List the branches the ticket needs, in dependency order. The first branch is the choice between options A / B / C from the brief (or a mix); later branches depend on it. Typical branches:
- Purpose: why, for whom, what changes for staff or customers (owner [Каспер] if not written down).
- Scope: what is in, what is explicitly out.
- All entry points into the behaviour (site, partner, back office, jobs, events).
- Data: new fields, null and defaults (primitive + NOT NULL?), migration, backfill.
- External calls: outbox (rule 006), idempotency, which errors are retried.
- Concurrency and async: two quick changes, two events from one request.
- Permissions: enforced on the server, not only hidden in the UI (rule 010).
- API contract change first (rule 008).
- Tests that prove each acceptance criterion.
- Rollout: deploy order of services, manual runbook steps, rollback.

Use the history from 2.1: a branch where this code already broke before gets a question even if the spec looks clear. Drop every branch already answered by a source; mention it once with the source (`Q-NN`, spec section, ADR) so the user sees it was checked.

## 4. Interview
- One question per message, numbered `G-1`, `G-2`, …; ask a question only when the branches it depends on are settled.
- Each question has: the question; one line on why it matters (what breaks if guessed wrong); a recommended answer; its source on a separate line, filled strictly: a concrete reference (acceptance criterion number, `Q-NN`, spec section, ADR, rule, `file:line`, tracker comment) or exactly "источника нет" — never both, never "no source" next to a reference; a proposed owner:
  - **[Я]** technical choice inside the ticket;
  - **[Антон]** architecture, API, scope, PR order, anything touching other people's work;
  - **[Каспер]** business behaviour: what customers get, when, which emails, money rules.
- Wait for the user's answer. He may: decide (→ decision), name an owner (→ open question), or say "не знаю" (→ explain briefly as a tutor, then propose the owner).
- Never decide business behaviour yourself, even if the recommended answer looks obvious.
- Already asked, no answer yet: if the same question is already put to its owner (tracker comment, `Q-NN` in Open, PR comment) and is unanswered, do not ask the user whether to ask again. Mark it `уже задан (<where, date>), ждём`, state the interim behaviour to use until the answer, and only ask the user whether he agrees with that interim behaviour. In the summary it goes to a separate "Ждём ответа" list, not to the questions to send.
- Interim behaviour while a fork is open: if the code depends on an unanswered choice (option a or b, A/B/C), the interim behaviour covers only what is the same for every branch (where in the code, which tests, which events and integrations to check) and leaves the fork open. Never plan one branch in detail as the default, and never start code that depends on the fork.
- "Why" before "how": for every ticket check that its purpose is written down: why the change is needed, who benefits, what people will do differently (for example: what staff will do with the records they now see, whether customers will be contacted). If the purpose is missing or only implied, that is a question for [Каспер] (business owner), separate from the technical questions for [Антон]. the lead decides how; the business owner decides whether and why.
- No cap on questions, but past ~15 say the ticket is probably too big and propose splitting it.
- Finish when no branch is open. Do nothing else until the user confirms the summary.

## 5. Summary
In Russian, three groups:
- **Решено (Я):** decisions with one-line reasons.
- **Вопросы Антону:** each as a ready-to-send message.
- **Вопросы Касперу:** each as a ready-to-send message in Swedish (team chat language), with a Russian gloss for the user.
- **Ждём ответа:** questions already asked earlier, with where/when and the interim behaviour. At most one gentle reminder text per owner, only if the user asks for it.
- **Не заведено:** missing source-task, registry entry or spec from the paperwork check.
- **Выбранный вариант:** A / B / C (or a mix), who decided, and what was deferred to its own ticket.
Group the questions per person so the user asks once, not piece by piece.

## 6. Write (only after the user says ok)
- `OPEN_QUESTIONS.md`: re-read the file right before writing; next number after the maximum in Open and Decisions; under the right `### <group>`; exact format `- **Q-NN. Title** (source). Question. Until answered — behaviour to use. Blocks: tasks.` the user's own decisions go to Decisions in the file's format.
- Spec: where behaviour is undecided, write "undefined — see Q-NN" (rule 002.4).
- Paperwork, if missing: source-task file `specifications/product/source-tasks/<tracker id>.md` with the original tracker text (never edited afterwards), a task in `FEATURE_REGISTRY.yaml` (status `planned`, criteria with source labels per rule 002.6), a spec from `_TEMPLATE.md`, then regenerate the index (`agent-rules/scripts/gen_spec_index.py`, convert its output to CRLF).
- Plan: a `## Plan` section in `specifications/logs/YYYY-MM-DD-<topic>.md` with the decisions and the question numbers.
- Keep CRLF line endings. Never write to tracker; draft comments for the user instead. Never commit; give the user the `git add` / `git commit` commands.
- Then suggest the first second-opinion checkpoint (after plan and decisions).

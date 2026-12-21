---
name: pr-grill
description: Use when the user asks to be grilled on his own diff before a PR or code_review (/pr-grill): Claude examines him question by question and lists findings and topics to study.
disable-model-invocation: true
---

# PR grill (before code review) — LOCAL TEST VERSION

Goal: Claude acts as a strict reviewer and examiner on the user's own change, before he hands it to the lead. Two results: real findings to fix before the PR, and topics the user should learn. It is a test: Claude does not give the answer before the user answers.

Talk to the user in Russian. Run only when the user asks (`/pr-grill`).

## 1. Gather silently (read only)
- The diff of the ticket branch: `git diff origin/master...HEAD`. Say how old `origin/master` is (last fetch) and ask the user to fetch if it is stale.
- The task's acceptance criteria (registry), spec, test document `features-test/<TASK-ID>-TEST.md`.
- Other open PRs touching the same files (GitHub, read only).
- If available: `~/dev-radar/projects/ticket-checklist.md`.

## 2. Prepare questions
Pick the 8-15 most important lines or decisions in the diff. For each, a question from these families:
- The five questions: what if null; what if it fails halfway; what if it runs twice; what if twice at the same time; how would we know it broke.
- Which acceptance criterion this line serves, and which test proves it.
- Is every hidden UI action also enforced on the server; what does the frontend really send.
- External calls: inside a transaction? outbox? retried errors?
- Migration: defaults, NOT NULL, rollback; deploy order with other services.
- Conflicts with other open PRs on the same files.
Order from easy to hard. Point each question at `file:line`.

## 3. Examine
- One question per message, numbered `P-1`, `P-2`, …, with `file:line`. No hints and no recommended answer up front.
- After the user answers, give a verdict and a short reason with the code reference:
  - ✅ correct and the code agrees;
  - ⚠️ partly right, or right but the code/test does not show it;
  - ❌ wrong, or a real gap in the code → record as a finding.
- "Не знаю" is fine: explain briefly as a tutor (the mechanism, not just the answer), mark ⚠️ as a topic to study, check whether the code has the gap.
- Do not edit code during the grill.

## 4. Result
In Russian:
- **Score:** count of ✅ / ⚠️ / ❌.
- **Fix before PR:** each ❌ finding with `file:line` and what to change. The grill is passed when no ❌ is left open.
- **Study:** topics from ⚠️ answers, each with one line on what to read or try.
- **Questions the lead will likely ask:** 2-3, so the user is ready for the real review.
- Offer to fix the findings (only if the user asks), and to add generalized, sanitized lessons (English, no names) to the dev-radar ticket checklist after the user's ok.

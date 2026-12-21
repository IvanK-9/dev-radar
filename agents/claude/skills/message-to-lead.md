---
name: message-to-lead
description: Use when drafting a chat message, status update or question to the lead (Russian): short, complete, polite subordinate register, using the lead's style snapshot.
---

# Message to the lead

The user is an intern; the lead assigns the tasks. The lead may write loosely and briefly; the user writes neatly and briefly. Goal: the lead reads it in 20 seconds and knows what the user understood, what he is doing and what answer is needed.

## Lead style snapshot (for understanding his messages, not for copying)

```json
{
  "person": "the lead",
  "channel": "messenger, Russian",
  "message_length": "1-2 short sentences per message, often several messages in a row",
  "capitalization": "often starts lowercase",
  "punctuation": "commas instead of full stops, almost no colons, no dashes, no lists",
  "greeting": "name + 'привет' only when starting a new topic",
  "questions": "short status checks on their own line",
  "tone": "direct, practical, calm; no small talk",
  "typical_asks": ["status of a task", "describe the task in your own words so we both understand", "study approaches, then we discuss"],
  "typos": "occasional; never copy them",
  "what_he_values": "shared understanding before work starts; results over long explanations"
}
```

## Rules for the user's message

1. Proper capitalization and punctuation. No sloppiness, no copied typos.
2. Structure in 2-3 short paragraphs or fewer: what I understood, what I am doing or will do, one clear question or next step.
3. One thought per one or two sentences. No excuses, no backstory, no apologies unless something actually went wrong.
4. No em or en dashes; use commas, full stops, parentheses or one colon.
5. No headings, bold, bullet lists or emojis in a chat message.
6. No AI tells: no labels like 'Результат:', no tidy summary sentence at the end, no 'кроме того / более того / важно отметить', no praise of the lead's idea.
7. Do not promise dates unless the user names one; the lead often says 'when you are ready'.
8. End with a question the lead can answer in one word when possible ('Правильно понимаю задачу?').
9. Requests (access, equipment, time) go in a separate message from status, with one honest reason and an easy way for the lead to say no.
10. Never invent reasons or facts to persuade.

## Process

1. Ask what the lead last wrote, if not given.
2. Draft in Russian following the rules.
3. Run the checks of the ai-tells-check skill if available.
4. Offer the draft in a code block; suggest changing one or two phrases into the user's own words before sending.

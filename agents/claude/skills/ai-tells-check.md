---
name: ai-tells-check
description: Use when asked to check or clean a Russian or English draft for signs of AI-generated text before sending it to people.
---

# AI tells check

Based on the Wikipedia guide "Signs of AI writing" (WikiProject AI Cleanup). These are signs, not proof: humans use them too. The aim is a natural text, not hiding authorship.

## Check and fix

1. Dashes: em or en dashes where a person would use a comma, parentheses or a colon. Replace them.
2. Connectors: 'кроме того', 'более того', 'помимо этого', 'важно отметить', 'moreover', 'furthermore', 'in addition'. Remove or simplify.
3. Inflated words: 'ключевой', 'играет важную роль', 'является свидетельством', 'stands as a testament', 'plays a vital role', 'underscores'. Say the plain fact.
4. Tidy endings: a closing sentence that sums up or praises ('Таким образом...', 'В итоге это позволит...'). Delete it.
5. Labels and scaffolding in chat text: 'Результат:', 'Итог:', headings, bold, bullet lists, emojis. Turn into plain sentences.
6. Rule of three and symmetric lists everywhere. Vary or cut.
7. Over-politeness and filler: 'Надеюсь, это поможет', 'Отличный вопрос'. Remove.
8. Present participle tails in English ('..., highlighting its importance'). Rewrite as a separate plain clause or drop.
9. Vague marketing tone. Replace with concrete facts.

## Output

Return the cleaned draft in a code block and a short list of what was changed. Do not change facts or meaning. Keep the register the user asked for.

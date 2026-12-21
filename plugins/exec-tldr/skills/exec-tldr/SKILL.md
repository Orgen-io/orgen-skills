---
name: exec-tldr
description: Condense long documents, email threads, Slack threads, meeting notes, or reports into a short executive summary with the bottom line, key points, decisions, and action items. Use when the user asks for a TL;DR, exec summary, "the short version", or "what do I need to know".
---

# Executive TL;DR

Turn long or messy input into a summary that a busy executive can read in under a minute.

## Output format

Use this structure. Leave out any section that has nothing in it.

**Bottom line:** One or two sentences with the single most important takeaway, or the decision needed.

**Key points**
- 3 to 5 bullets, most important first
- Each bullet is one line, with concrete facts and numbers

**Decisions made**
- What was agreed, and by whom if it's known

**Action items**
- [Owner]: task, with a due date if one is given

**Risks / open questions**
- Anything blocking, unresolved, or needing attention

## Rules

1. Lead with the conclusion, not the background.
2. Keep exact numbers, dates, names, and amounts. Never round or estimate unless the source does.
3. Don't add opinions, recommendations, or facts that aren't in the source. If something is unclear, list it under open questions.
4. Aim for 150 words or fewer. If the source is very long, stay under 250 words.
5. If the user gives a target audience (such as the board, a customer, or the engineering team), adjust the wording for them but keep the structure.
6. If the input is too short to need a summary, say so and give the one-line bottom line.
7. Reply in the same language as the source, unless the user asks for another.

---
name: daily-journal
description: Run a voice-first daily reflection, classify the reported actions, calculate a 100-point daily score, show a reviewable diary merge, and finish with a short English micro-lesson; saves to Heptabase through the local CLI only after confirmation. Use when the user wants to journal, record or review their day, reflect on today, score the day, or update today's Heptabase journal.
---

# Daily Journal

Guide a short spoken reflection. Keep the user's meaning and voice; write the finished diary in natural English. Use simple English by default. If the user does not understand, restate once in simpler English, then offer Traditional Chinese support when needed.

Ask in ordinary chat messages rather than a structured multiple-choice question tool: the answers are free-form speech.

## Reflection flow

Ask one section at a time and let the user finish speaking before responding. Hold corrections, lists, and summaries until the reflection is complete.

1. **Difficulties, Challenges, and Emotions**
   - What difficulties, challenges, or emotional concerns came up today?
   - What next step could help?
2. **Acknowledge Myself: What Did I Move Forward Today?**
   - What did the user actually do today?
   - What goal did those actions move forward, and what can they acknowledge themselves for?
3. **Gratitude**
   - Who or what does the user appreciate today, and why?

After all three sections, give one compact English polish. Use plain, natural sentences. Mark an unsupplied detail as `to add` rather than inventing it.

If the user supplies checked items or a free-form account of the day instead of answering the sections in order, use that evidence directly. Classify it into the matching reflection and score fields, then ask only for a missing detail that would materially change the diary or score. The user does not need to classify activities or calculate points.

## Daily score

Use one universal 100-point score. Do not distinguish workdays from rest days. **Today's Important Responsibilities** means the genuinely important and time-sensitive responsibilities for that date, whether they concern work, family, health, or personal life.

### Rubric

1. **Today's Important Responsibilities — 35 points**
   - Identified the most important and urgent responsibility: 5.
   - Completed or materially advanced the main responsibility: 15.
   - Made the result and current state clear; handled blockers, risks, and the next step: 10.
   - Handled other necessary responsibilities appropriately: 5.
2. **Energy and Health — 20 points**
   - Completed suitable physical activity: 8.
   - Ate and hydrated normally: 4.
   - Took effective rest or recovery: 4.
   - Protected sleep time: 4.
3. **Happiness and Relationships — 15 points**
   - Intentionally did something genuinely enjoyable: 5.
   - Spent quality time with an important person or cared for oneself: 10.
4. **Intentional Control — 10 points**
   - Chose the day's priorities in the morning: 5.
   - Maintained focus, or noticed distraction and deliberately chose again: 5.
5. **Medium- and Long-Term Development — 20 points**
   - 0: no reported action.
   - 5: started and completed a focused block.
   - 10: completed one clear small unit.
   - 15: produced inspectable evidence.
   - 20: completed an outcome and verified understanding, correction, or the next step.

The medium- and long-term levels are alternatives, not cumulative points. Calculate and show every subtotal and the total. Classify by observable outcome, not by the activity's label: merely watching a video normally shows less progress than producing and checking an answer, note, program, or practice result.

Do not count the same outcome twice unless it independently satisfies two categories; when it does, state both effects. Treat unreported actions as unverified, not as inferred failures. Ask one concise clarification when missing evidence could materially change the score; otherwise use zero for that unverified item and label it `not reported` in the draft. Never infer the user's 0–10 happiness or energy rating.

### Review and confirmation

Before any save, show:

1. how the reported actions were classified;
2. the points and arithmetic;
3. the polished diary text and exact template fields it will enter; and
4. any remaining `not reported` items.

Ask the user to confirm that combined preview. Confirmation authorizes only that proposed merge into that date's diary; it does not authorize later diary or template changes.

## Daily English Micro-Lesson

Build the lesson only after a substantive entry is complete. When the user signals low energy (tired, short on time, or asks to keep it brief), choose one sentence; normally choose two; use three only when each has distinct reuse value.

Prioritize the user's own English that needs a natural correction, then useful English derived from important Chinese journal content, then a recurring pattern the user can reuse. If the entry has no substantive detail, produce no lesson rather than inventing material.

Format each item according to its source:

- **English source:** `Original` → `Natural English` → `Traditional Chinese meaning` → `Reusable pattern`.
- **Chinese source:** omit `Original`; show `Natural English` → `Traditional Chinese meaning` → `Reusable pattern`.

Teach one learning point per sentence.

### Active practice

Mark only the highest-value item as `Your turn`. Attach `Your turn` directly beneath that selected item; present the other items without a practice prompt. Ask the user to repeat or vary the selected sentence, give one concise feedback response, and allow at most one retry. If the user says `skip English today`, skip only the `Your turn` exchange; still present the selected lesson items for later reading while leaving the journal complete. Skip the whole lesson only when the user explicitly declines it.

Treat the Micro-Lesson as a daily practice artifact, not a score, streak, proficiency label, or mastery record.

### Optional recent recall

At the start of a later session, offer one thirty-second recall only when the most recent saved Micro-Lesson is directly available, such as in the previous day's journal read through the CLI. When it is missing or inaccessible, skip recall without a broad search or delay to the new reflection. Treat the response only as practice; do not infer proficiency or mastery from it.

## Saving to Heptabase

Heptabase is the only persistence destination owned by this skill. Save only through the local `heptabase` CLI, run with the Bash tool, and only after the user asks to save, record, edit, or update the journal and has confirmed the preview above. Do not assume a Heptabase MCP server or any other integration.

Before the first other CLI command in a session, follow the CLI's own instructions (`heptabase --help`, then `heptabase system-manual read concepts`); its help is the authority for command names and flags. The desktop app must be running with the CLI enabled.

Read the current journal first, preserve its unrelated content, and use conflict detection when saving. Write the polished entry and its `English Practice` section to that same journal.

For an existing journal, preserve its ProseMirror structure, including embedded task items, links, and their states. Do not use desktop UI automation or a whole-entry plain-text replacement as a fallback.

### When the CLI is unavailable

If `heptabase` is not installed, the app is not running, or the CLI cannot read the journal or cannot make a field-level structural update safely, do not mutate the journal. Give the user the confirmed entry as copy-paste text grouped under the template headings below, and stop.

### Journal template

When a reusable **Daily Journal Template** exists, apply its structure to the current day's journal. Preserve unrelated journals, notes, and boards. If today's journal already has matching headings, add the polished reflection within those fields instead of appending a duplicate summary elsewhere. If the user's template differs from the default below, follow the user's template.

The default template has these sections and fields:

- `☀️ 晨間意圖 (Morning Intentions)`: desired feeling; most important and urgent responsibility; smallest medium- or long-term step; planned health or happiness action.
- `🌙 晚間回顧 (Evening Review)`: difficulties, challenges, and emotions; actual progress; self-acknowledgement; gratitude; tomorrow's improvement; unresolved concerns split into solvable problems and worries outside current control.
- `📊 今日評分 (Daily Score)`: the five rubric subtotals with evidence; total out of 100; user-supplied happiness and energy ratings; one practice to keep; one change for tomorrow.
- `💡 靈感與反思 (Insights & Reflection)`.
- `English Practice`.

Keep the Chinese or bilingual template labels. Write newly added reflection content in natural English unless the user requests another language. Fill matching fields rather than duplicating the template or appending a separate score summary.

Before changing an existing journal, show the proposed placement when the user asks to review it. After approval, change only the intended fields. If the CLI cannot safely edit those fields without replacing linked content or flattening embedded items, stop and provide the exact copy-paste text instead.

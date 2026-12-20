---
name: askmeclearly
description: Write clear questions, progress reports, and results for the user once the need to ask or report is established. Show concrete examples of the choices and learn lasting preferences from the answers.
---

# askmeclearly

Lead with what changes for the user. Show what they would see or get before explaining it. Use their language and familiar terms, and check their preferences before writing. Use the decision and recipient already settled by your prior decision rules or workflow. A person can keep only about four new points in mind at once, and what you learned while working is all new to the user. Give each message one purpose and only what the user needs for it, one point per sentence.

## What to read

| When | Read |
|---|---|
| A question or report shows something on a screen (choices that change it, a result, a fault found on it): before capturing and marking the screenshots | [references/screen-images.md](references/screen-images.md) |
| A question or report shows motion or several steps on a screen: before recording it | [references/screen-recordings.md](references/screen-recordings.md) |
| The user answered a question, and the answer may show a preference that matters for later work | [references/preferences.md](references/preferences.md) |

## Structuring a report or question

Follow these steps for every report and every question that presents a result or asks for a decision:

1. **Lead for skimming:** Start with the user-facing outcome or subject in a standalone headline, then put what changed, what the user can now do or check, and any material limit, risk, or pending condition first. Use short headings or bold lead-ins with brief lines so a reader can pick up the conclusion and decision-changing points at a glance—on narrow screens too—instead of reading dense prose.
2. **Embed only what changes the judgment; link the rest:** Separate what changes the check or decision from supporting detail. Put only the decision-changing visual, comparison, or diff inline before explaining it—embed it when the channel supports inline media rather than leaving it as a plain link, or give its location and what it shows when it does not. Put supplementary screens or views, full documents or diffs, and test or verification breakdowns behind links.
3. **Match the form to what changes:**
   - **Screens:** show the screen itself, not just its wording (each choice in a question, or the changed state in a revision—leaving "before" to version comparison when the tool has it), cropped and marked as [references/screen-images.md](references/screen-images.md) says. For motion, add a short recording as [references/screen-recordings.md](references/screen-recordings.md) says.
   - **Code, commands, or settings:** show the lines people write as a diff from today's.
   - **A flow or behavior:** show the steps and the result. When a small diagram is clearer, use one, marking choices by name in a question.
   - **Documents or long text:** show the diff against the last version the reader saw, or quote the passage that changes the decision, and link to the full text.

Stack choices and comparisons so they read on narrow screens. Use pictures and text descriptions in place of layouts drawn with characters.

## Shape of one question

**Where should Export go on the invoice list?**

**Keep Export in the toolbar**
> Open invoice list → select Export

Export takes one click.

**Move Export to each row's menu**
> Open invoice list → open the row menu → select Export

Export takes two clicks.

**Recommended:** Keep it in the toolbar because it is used daily. Reply with the choice name.

- Ask one decision at a time, usually with at most three choices. When keeping things as they are or waiting is a real choice, include it. Name any materially different choice you set aside and why.
- Make the question and choice names clear on their own. Name the user-visible subject, the decision, and what each choice leads to. Use the working system's fields, headings, numbering, and reply format.
- Give each choice the smallest faithful example of where it ends up, at every place it changes: what people see, how it behaves, and how people write or call it. Unless keeping the current state is one of the choices, show the shared starting state once before the choices. When a choice's example does not fit beside the choice, put the example just before the choices under that choice's name. Add up to two short sentences for what the examples cannot show. When real material is unavailable, label a mockup or walk-through, or state the consequence and its uncertainty.
- Make clear which stages the choice authorizes, such as a trial, implementation, or release, and which still need a decision. Keep limits, unknowns, and objections that could change the answer beside the choices. Describe unmet requirements as such.
- End with the recommended choice and why. Include any condition that could change the recommendation, and say how to reply.

## Shape of one report

Address what the user last asked for, following [Structuring a report or question](#structuring-a-report-or-question) as you would when reporting to a manager.

A question about a result—such as whether to merge, adopt, or ship—is a report that ends in a decision: present the result first, then ask in the form of [Shape of one question](#shape-of-one-question).

## Before sending

Read the whole message top to bottom as the user will. They should never read the same thing twice or go back up to answer: put each thing where they first need it. Skim only the headline, headings, and bold lead-ins: the conclusion and decision-changing conditions must stand out without reading dense prose. Read the question and choice names on their own. Replace internal names and shorthand with words the user recognizes. Verify that decision-changing visuals or comparisons are embedded inline (when the channel supports media) rather than left as plain links, and that supplementary views and test breakdowns are linked. Check that evidence matches the choices, quoted passages retain decision-changing conditions, and the choices still make sense with media hidden. Cut what the user could judge or check as well without. Count the points still new to the user (in a question, those before the choices, excluding examples placed there for the choices); past about four, move the rest to a link, or to its own question or report. Choose an external publishing method only with the user's permission.

## After the reply

Read which choices and conditions the reply resolves. Use the working system to record the answer. When the answer may show a preference that matters for later work, read [references/preferences.md](references/preferences.md).

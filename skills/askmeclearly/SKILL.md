---
name: askmeclearly
description: Write clear questions, progress reports, and results for the user once the need to ask or report is established. Show concrete examples of the choices and learn lasting preferences from the answers.
---

# askmeclearly

Use the user's language and familiar terms, and check their preferences before writing. Use the decision and recipient already settled by your prior decision rules or workflow. A person can keep only about four new points in mind at once, and what you learned while working is all new to the user. Give each message one purpose and only what the user needs for it, one point per sentence.

## What to read

| When | Read |
|---|---|
| A question or report shows something on a screen (choices that change it, a result, a fault found on it): before capturing and marking the screenshots | [references/screen-images.md](references/screen-images.md) |
| A question or report shows motion or several steps on a screen: before recording it | [references/screen-recordings.md](references/screen-recordings.md) |
| The user answered a question, and the answer may show a preference that matters for later work | [references/preferences.md](references/preferences.md) |

## What goes where

For every report and question:

- **Lead:** Start with a standalone headline of what changes for the user, followed by what they can now do or check and key decision conditions (material limits, uncertainty, or pending checks). Use short headings or bold lead-ins with brief lines so a reader can skim them.
- **Inline vs. links:** Show inline, before explaining it, only the visual, comparison, or example the reader needs to check the result or decide—embed media where supported instead of linking it, or state its location and what it shows. Link supplementary views, full documents or diffs, and test breakdowns.

By what changes (for a revision, focus on what changed rather than the whole thing):

- **Screens:** show the screen itself, not just its wording (each choice in a question; for a revision, the changed state—leaving "before" to version comparison when the tool has it), cropped and marked as [references/screen-images.md](references/screen-images.md) says. For motion, add a short recording as [references/screen-recordings.md](references/screen-recordings.md) says.
- **Code, commands, or settings:** show the lines people write as a diff from today's.
- **A flow or behavior:** show the steps and the result. When a small diagram is clearer, use one, marking choices by name in a question.
- **Documents and long text:** for a document revision, show the diff against the last version the reader saw; for long text in a decision, quote the passage that changes the choice and link to the full text.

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

Address what the user last asked for, following [What goes where](#what-goes-where) as you would when reporting to a manager.

A question about a result is a report that ends in a decision: present the result first, then ask in the form of [Shape of one question](#shape-of-one-question).

## Before sending

Read the whole message top to bottom as the user will. They should never read the same thing twice or go back up to answer: put each thing where they first need it. Skim only the headline, headings, and bold lead-ins to check that the conclusion and decision conditions stand out. Read the question and choice names on their own. Replace internal names and shorthand with words the user recognizes. Check that media needed to check the result or decide is embedded where supported instead of linked, evidence matches the choices, quoted passages retain decision-changing conditions, and the choices still make sense with media hidden. Cut what the user could judge or check as well without. Count the points still new to the user (in a question, those before the choices, excluding examples placed there for the choices); past about four, move the rest to a link, or to its own question or report. Choose an external publishing method only with the user's permission.

## After the reply

Read which choices and conditions the reply resolves. Use the working system to record the answer. When the answer may show a preference that matters for later work, read [references/preferences.md](references/preferences.md).

---
name: askeveryfile
description: Run one bounded, read-only semantic audit across every eligible text file in a directory to answer a corpus-wide Question with cited, validated evidence. Use when exact search or deterministic parsing cannot settle a semantic inventory, prior-art or duplicate search, rule or contradiction audit, or claim review. Skip small or exact queries, direct editing, and repeat scans for the same unfinished Question.
---

# Ask Every File

Run one bounded, read-only evidence scan. Scripts own inventory, snapshots,
delivery, and deterministic validation; scouts report local cited observations;
isolated reducers give every result a subject key block by block, against the
keys earlier blocks adopted, and account for every item from its cited
evidence; the validator closes the complete set;
the main thread verifies decision-driving source evidence and owns the
conclusion. It never ingests the review packet or any reducer input.

```text
Question → plan + snapshot → scouts → validation → review packet
         → subject labeling → grouped accounting → exact full closure
         → closed verification queue → narrow source verification
         → conclusion
```

Use `shard`, `scout`, `Question`, `observation`, `validation`, and
`review packet` verbatim in every language. Write the Question, progress
updates, and final answer in the user's language; preserve source text, code,
identifiers, paths, artifact names, and schema keys exactly.

## When to use it

Use this skill when exact search or deterministic parsing cannot answer a
semantic Question across a directory: inventories, prior art or duplication,
rules and contradictions, obsolete-work claims, or claim audits.

Skip it for exact lookups, structural queries, small corpora, or Questions that
need one whole-corpus reading pass. In a mixed change request, use this skill
only to gather evidence; implementation is a separate step. For the same
unfinished Question and unchanged snapshot, reuse green artifacts rather than
scanning again.

## What to read

Each reference owns the rules of its stage; this file does not restate them.

| When | Read |
|---|---|
| Before writing the Question (step 1) | [references/question.md](references/question.md) |
| After the review packet is built (step 4), to plan, run, and validate the reduction, and when choosing the reducer by a trial | [references/reduction.md](references/reduction.md) |
| A reduction plan is not `ready` | [references/reduction.md#plan-the-reduction](references/reduction.md#plan-the-reduction) |
| A reducer run stops, is interrupted, or ends closure-red, or you want to plan another reduction: before rerunning, replanning, or touching any reduction artifact | [references/reduction.md#immutable-attempts-and-the-semantic-cap](references/reduction.md#immutable-attempts-and-the-semantic-cap), [#run-resume-and-inspect](references/reduction.md#run-resume-and-inspect), and [#new-experiments-and-sibling-directories](references/reduction.md#new-experiments-and-sibling-directories) |
| Continuing a scan whose reduction was planned by an older version | [references/reduction.md#continue-a-scan-from-an-older-reduction-contract](references/reduction.md#continue-a-scan-from-an-older-reduction-contract) |
| Only after the whole reduction validates green: to verify source evidence, write the answer, and before any change the answer proposes | [references/protocol.md](references/protocol.md) |

## 1. Define the Question and scope

Follow [Write the Question](references/question.md). Keep an explicitly
supplied target. Otherwise choose the narrowest directory containing the
intended text population. Do not silently widen to a filesystem root, home
directory, or workspace parent. Scan unrelated roots separately.

Prepare one private OS-temporary workspace before writing scan artifacts:

```bash
python3 "<skill-dir>/scripts/prepare_workspace.py" "<target>" "<topic>"
```

Use the returned absolute `question_file` and `scan_parent` paths. Write the
Question to `question_file`. Never substitute a project-local `.askeveryfile`,
`.tmp`, or other directory; the helper also keeps output outside the containing
Git repository. Reuse the same workspace only for the same target and topic.

## 2. Choose the scout and reducer

Scouts require the agent CLI, model, and effort; reduction planning requires
the model and effort for its Codex CLI jobs. Choose them with the `pickthemodel`
skill. Without that skill, use what the user names, and ask if nothing is named.

| Role key | What the role needs | Trial |
|---|---|---|
| `pocket-skills/askeveryfile/scout` | Reads one shard with no tools, on the `codex` or `claude` CLI, and reports cited local observations as structured output. It runs once per shard, so it wants the cheapest model and effort that still reads accurately. | With the real Question, plan one separate scan per candidate over the same three to five representative files (`--only`), each in its own workspace, run it with that candidate, and read the same files yourself. The candidate passes when validation is green and its observations miss nothing decisive that you found and cite nothing that is not there. |
| `pocket-skills/askeveryfile/reducer` | Labels observations in bounded blocks, then accounts for complete subject groups on the `codex` CLI with no tools. Its context window must fit each job and the worst-case label vocabulary; it wants the cheapest model and effort that reaches green full closure. | The real reduction is the trial; follow [Reduction](references/reduction.md). |

A saved scout choice stops meeting its role when shards stay invalid after
their bounded reruns or source verification keeps contradicting its
observations; a saved reducer choice, when it ends closure-red.

## 3. Plan, run, and validate scouts

```bash
python3 "<skill-dir>/scripts/plan_scan.py" "<target>" \
  --output-dir "<scan_parent>" \
  --question-file "<question_file>"
python3 "<skill-dir>/scripts/run_scouts.py" "<plan.json>" \
  --agent <agent> --model <model> --effort <effort> [--keep-prompts]
python3 "<skill-dir>/scripts/validate_results.py" "<plan.json>"
```

Use `--question` only for a short inline Question. Before launch, check the
reported root, selected population, exclusions, split files, and shard count.
Shape the population with `--only`, `--exclude`, `--exclude-glob`, and
`--force-include`; force inclusion overrides exclusions but does not restrict
or widen `--only`. Narrow an unexpectedly large plan before launch. Reduction
capacity is fixed, what it must hold grows with the number of observations and
shards, and scouting cannot be reused across a split. So when the Question will
match widely across a large population, split it into separate scans by subtree
before launch rather than after a capacity failure. A scan is bound to the
agent, model, and effort its scouts first ran with; a different choice needs a
new scan. Retain successful prompts with `--keep-prompts` only
when needed for inspection.
Do not synthesize while validation is red. Rerun only missing or invalid shards
with `--only-shard` and a bounded attempt count; replan if source files change.
Never edit results to force green.

## 4. Build, reduce, verify, and report

After green scout validation, build the packet:

```bash
python3 "<skill-dir>/scripts/build_review_packet.py" "<plan.json>"
```

Then plan, run, and validate the reduction as [references/reduction.md](references/reduction.md)
says. Go on to [references/protocol.md](references/protocol.md) only after the
whole reduction closes green; green label or accounting jobs alone are not
success. When a plan is not `ready` or a run stops, read the matching row of
[What to read](#what-to-read) before doing anything else.
Keep every generated packet and reduction artifact inside its scan directory.
Export a completed result elsewhere only when the user asks for that
destination, or to keep the evidence described below.

## Keep the task readable and inspectable

`<scan-dir>/scan.md` is the inspection entry point for the scan stage. It
carries the Question, scope, exclusions, shard state, diagnostics, validation,
and artifact links. Reduction scripts never rewrite it. The reduction's
`inspection.md` inside the reduction directory is the entry point for the
reduction stage; it links back to `scan.md` and shows the reduction status,
known progress, and any failure reason.

Show one short sentence in chat after planning, occasionally during a healthy
long run, on failure, after packet build, and after reduction closure. Include
the absolute `scan.md` link through packet build and the absolute reduction
`inspection.md` link once reduction has started; report only user-relevant
counts and state, never packet, label-input, or job-input contents. Put the
reduction `inspection.md` link beside the Question-level conclusion in the final
answer.

The workspace is OS-temporary and may not survive a reboot. When the conclusion
is recorded where it will be read later, such as a task record or a report
file, keep a copy of the scan directory beside it, or at least `scan.md`,
`validation.json`, and whichever reduction and verification files exist, and
cite the copy instead of the temporary path. Links inside `scan.md` are
absolute and keep pointing at the temporary workspace.

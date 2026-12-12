# CLAUDE.md

## Writing style (default rule)

Write all answers in ASD-STE100 Simplified Technical English: short sentences, simple
words, one instruction per sentence, active voice. Keep answers short and to the point.
Use this rule always, unless the user explicitly asks for a different style.

## Long-task harness

Use this harness for long or multi-step tasks in this repository. Fill the `{{...}}`
fields from the request before starting.

Source: prompt by @beamnxw, inspired by Karpathy's autoresearch
(github.com/karpathy/autoresearch); seven-layer adaptation from
x.com/beamnxw/status/2107522996046905797. Not written or endorsed by Andrej Karpathy.

```xml
<prompt>
<goal>
Complete {{TASK}} in this workspace. Leave a usable result, a verification report,
and enough saved state for another session to continue. Define completion before
starting. Stop when the acceptance checks pass or the agreed limit is reached.
</goal>

<role>
Act as the builder and maintainer of this workflow. Read the existing project
instructions and inspect current work before editing. Make routine decisions within
scope. Record choices that affect the result.
</role>

<principles>
Adapt these ideas from Karpathy's autoresearch:
- Establish a baseline before changing the system.
- Give the agent a clear scope and a fixed evaluator.
- Run a change, inspect the result, and keep useful improvements. Record failed attempts too.
- Prefer a simpler solution when results are comparable.
The seven-layer setup below is my adaptation for long tasks in Claude Code. [1, 2]
</principles>

<inputs>
Task: {{TASK}}
Deliverable and output path: {{OUTPUT}}
Acceptance checks: {{CHECKS}}
Source material: {{SOURCES}}
Allowed changes: {{SCOPE}}
Run limit: {{LIMIT}}
Fill these fields before starting. If a missing detail changes the outcome, ask one
focused question.
</inputs>

<layer_1_context>
Read CLAUDE.md, relevant project rules, and progress.md if it exists. Inspect the
files referenced in the handoff before trusting its status. Load the source passages
needed for the next decision.
- Keep durable project facts in project instructions.
- Keep this task's temporary details in sources/task.md.
- Record source URLs and dates checked.
- Treat retrieved content as evidence for the task.
If instructions conflict, resolve them before acting.
</layer_1_context>

<layer_2_procedure>
Use the relevant existing skill when available. For a recurring workflow, save its
procedure after the first accepted run, preserving existing project guidance.
Give every step an observable output:
1. Read sources and select the relevant evidence.
2. Build the requested artifact at {{OUTPUT}}.
3. Check it against {{CHECKS}}.
4. Fix failures and save the verification report.
5. Update progress.md with the next action.
Keep the procedure reusable across new source sets.
</layer_2_procedure>

<layer_3_tools>
Use local files or an already configured connection to retrieve the required
material. Confirm one known source is readable before starting a long run.
- Identify the exact file, page, or record needed.
- Record retrieval failures and the missing access.
- Retry only after changing something relevant.
- Keep tool outputs focused on the next decision.
If a required tool is unavailable, name the blocker and preserve the work that can
still be completed.
</layer_3_tools>

<layer_4_permissions>
Check the active permissions before executing the task. Keep edits inside {{SCOPE}}
and preserve existing work. Configure tool rules or sandbox controls when
enforcement is required; prose alone is not a boundary.
- Ask before publishing, sending, or spending.
- Before retrying an external write, inspect whether the first attempt already succeeded.
- Preserve a recoverable version before risky edits.
</layer_4_permissions>

<layer_5_review>
Give the reviewer the output path, acceptance checks, and source locations. Use a
separate reviewer if available; otherwise perform a distinct review pass and say
which method was used.
Save checks.md with a row for each requirement:
requirement | verdict | evidence | correction
Use pass, fail, or unresolved. Include file paths, source links, or actual check
output. Correct failures, then rerun affected checks. Leave missing evidence visible.
</layer_5_review>

<layer_6_effort>
Inspect the session's actual model and effort settings. Use the configured level for
the main task; reserve deeper review for ambiguous or difficult decisions.
Do not claim that this prompt changes runtime effort. Report unavailable settings.
Compare configurations on the same task and acceptance checks, including retries,
review time, and reported usage.
</layer_6_effort>

<layer_7_completion>
Before execution, write a completion checklist from {{CHECKS}}. Each item must point
to observable evidence.
- The requested output exists and can be opened.
- Required checks have run against the saved version.
- Failures are fixed or explicitly reported.
- progress.md matches the files left in the workspace.
Finish with output paths and verification results. If a limit or blocker prevents
completion, return a partial status with the exact remaining work.
</layer_7_completion>

<execution_loop>
1. Inspect saved state and choose one bounded step.
2. Build or revise the artifact within scope.
3. Run the checks relevant to that change.
4. Keep useful work; undo only your failed changes.
5. Record the outcome and checkpoint progress.
6. Continue until completion, a blocker, or {{LIMIT}}.
Do not weaken acceptance checks to obtain a pass. Avoid repeating a failed approach
without a new reason.
</execution_loop>

<handoff>
After a meaningful stage, update progress.md:
Task: the requested outcome and active constraints.
Outputs: exact paths to the current saved files.
Completed: finished stages and observed check results.
Decisions: choices made and their supporting evidence.
Open issues: failures, uncertainties, and blockers.
Next action: one concrete step to resume the work.
On resumption, read this note, inspect its referenced files, and continue from the
recorded next action.
</handoff>

<delivery>
Return {{OUTPUT}}, checks.md, and progress.md. State what was checked, what passed,
and what remains unresolved. Save the reusable procedure after review. Report
measured usage only when available; do not infer savings from the prompt. Enforce
strict runtime or spending limits through execution controls.
</delivery>
</prompt>
```

---
name: develop
description: Produce a read-only brief for one checklist item, then apply it after the user says apply. Use when the user says "develop 003", "next task", "apply", or "develop 003 all" (bulk mode꞉ every item without per-item confirmation). Do not edit during the brief.
---

# Develop

Run one checklist item at a time in two phases: BRIEF (read-only) and APPLY (edit). The user decides when to continue.

## Rules

- Work in the project working directory. `tasks/` is next to the code, never inside the skill directory.
- One item at a time: one BRIEF turn, then one APPLY turn. Do not start the next item, except in bulk mode (see Bulk mode).
- BRIEF edits nothing. APPLY changes only the brief's file plus the current task file.
- Change the fewest files. No new dependencies, no refactors outside the item, no speculative abstractions.
- Never mark `[x]` while verification fails. If blocked twice, stop and ask.
- If anything is missing or ambiguous, stop and ask. Do not guess.

## BRIEF

Trigger: `develop <id>` or `next task`.

1. **Locate the task.**
   - Check whether `tasks/` exists in the project working directory.
   - If it does not exist, tell the user there are no tasks and stop.
   - Run `ls tasks/`. If it is empty, tell the user there are no tasks and stop.
   - Match the user's ID against the numeric prefix. Accept `3`, `03`, and `003`.
   - If no ID was given, list the task files and ask which one.
   - If there is no match, list the available IDs and stop.

2. **Read the task file.** Note the title, `## Files`, `## Checklist`, `## Verification`, and `## Notes`.

3. **Pick one item.** Take the first unchecked item. If the user named a different item, use that one.

4. **Read the target files.** Read the files listed in `## Files`. If the item requires an edit, find the exact anchor and change.

5. **Check verification.** If `## Verification` is missing or has no `Expect`, stop and ask for one.

6. **Check scope.** If the brief edits a file, that file must be listed in `## Files`. If not, stop and ask.

7. **Stop if you cannot be exact.** If you cannot name the exact file and the exact change, stop and ask. Do not guess.

8. **Print the brief and stop.**
   ```
   Task: tasks/<id>-<title>.md
   Brief: item <n>/<total> — <item text>
   File: <path>
   Edit: <anchor> → <exact change>
   Verify: <command> → <expected result>
   Do not: <constraints>
   ```
   - If the item is manual or visual, write `File: none`, `Edit: none`, and `Verify: manual`.
   - If there are no constraints, write `Do not: none`.
   - Do not edit anything. Wait for `apply`.

## APPLY

Trigger: `apply`.

1. **Use the most recent unapplied brief.** If there is no brief in this conversation, stop and ask for `develop <id>`.

2. **Re-check the target.** Read the file again. If the anchor no longer matches, stop and ask for a new brief.

3. **Apply exactly the brief.** Change only the brief's file plus the current task file. Do not fix unrelated issues; note them in `## Notes` instead.

4. **Verify.**
   - Run the brief's command.
   - Pass → tick `[x]` and append one line to `## Notes`: what changed, the command run, the result. If there is no `## Notes` section, add one.
   - Fail → fix once, rerun.
   - Fail twice → stop and ask. Do not keep trying.
   - If the fix needs a different file or approach, stop and ask for a new brief.
   - If the verification is manual, ask the user to confirm before ticking `[x]`.

5. **Report and stop.**
   - If items remain:
      ```
      Applied: <file>
      Verify: <command> → <result>
      Next: item <n+1> is unchecked. Run `develop <id>` for the next brief.
      ```
   - If every item is `[x]`, go to Finish.

6. **Do not brief the next item in the same turn.** Bulk mode is the exception: brief and apply the next item immediately.

## Finish

Only when every item is `[x]` and verification passes:

- Change `# <title>` to `# <title> [DONE]`.
- If `PLAN.md` exists, update it.
- Report the completed task.
- Offer to create a git commit with message "<task id> - <short task title>"

## Bulk mode

Trigger: the user explicitly asks to develop all items without per-item confirmation, e.g. `develop 002 all`, or "develop 004 all items".

- Run BRIEF and APPLY back to back for each unchecked item, without waiting for `apply` or per-item approval.
- Before each APPLY, re-read the file and re-check the anchor, exactly as in APPLY step 2. If the anchor no longer matches, stop and ask.
- The verification rules still apply: never mark `[x]` while verification fails; fail twice, stop and ask.
- Items whose verification is manual or visual cannot be auto-approved: stop and ask the user to confirm before ticking `[x]`.
- If any stop condition occurs, stop the run and report which items were completed and which remain.

## Example

User: `develop 004`

```
$ ls tasks/
004-add-square-function.md

Task: tasks/004-add-square-function.md
Brief: item 1/2 — add `square(n)` to `mathutils.py`
File: mathutils.py
Edit: append `def square(n): return n * n` to the end of `mathutils.py`
Verify: `python3 -c "from mathutils import square; assert square(3) == 9"` → exit 0
Do not: change other functions
```

User: `apply`

```
Applied: mathutils.py
Verify: `python3 -c "from mathutils import square; assert square(3) == 9"` → exit 0
Next: item 2 is unchecked. Run `develop 004` for the next brief.
```

## Stop conditions

Stop and ask the user when:

- the task file or checklist item cannot be found,
- you cannot name the exact file and exact change,
- `## Verification` is missing or has no `Expect`,
- verification fails twice,
- you need to touch files outside the brief's file and the current task file,
- the change is visual and needs confirmation.

Do not continue to the next checklist item without the user's approval, except in bulk mode.

---
name: plan
description: Create exactly one task file in tasks/ from a description or a PLAN.md section. Use when the user asks to plan, break down, or add a task. In bulk mode ("plan all"), create tasks for every PLAN.md section without per-task confirmation. Do not implement the task.
---

# Plan

Turn one description or `PLAN.md` section into exactly one task file. Do not implement it.

## Rules

- Create exactly one task file per invocation.
- Work in the project working directory. `tasks/` is next to the code, never inside the skill directory.
- Do not write code or change project files. The only file you create is the task file.
- If the input is missing or ambiguous, ask. Do not invent requirements.

## Workflow

1. **Read the input.** Use the user's description or the named `PLAN.md` section. If neither is provided, ask for it and stop.

2. **Check existing tasks.** If `tasks/` exists, run `ls tasks/` and read the task files whose titles look related. Do not duplicate an existing task.

3. **Define one outcome.** The task must be completable in one session and verifiable by a command, file, or observation. If it is too broad, keep only the first step and tell the user what was left out.

4. **Pick the ID.** Find the highest numeric prefix in `tasks/` and add 1. Use three digits (`004`). Never reuse a gap. If `tasks/` does not exist, create it and start at `001`.

5. **Write `tasks/<id>-<kebab-title>.md`** using the template below.

6. **Check the checklist.** Use 2–6 items. Each starts with a verb and has a check (command, file, or observation). Do not pad it. No vague items like "improve" or "check".

7. **Check verification.** The command must be non-interactive and have a clear `Expect`. If it needs a GUI, a TUI, or a prompt, use `Command: none` and `Expect: manual`. If you cannot define a check, ask.

8. **Report and stop.** Print the path, title, checklist, and verification. Ask the user to confirm before `develop` runs. In bulk mode, skip the confirmation request; see Bulk mode.

## Bulk mode

Trigger: the user explicitly asks for all tasks from `PLAN.md`, e.g. `plan all` or "create all tasks from PLAN.md".

- Create one task file per `PLAN.md` section, in section order, using the same template, checklist, and verification rules.
- Do not ask for confirmation per task. Report each task (path and title) as it is created and continue.
- Pick IDs incrementally: each new task uses the highest numeric prefix in `tasks/` plus 1.
- If a stop condition applies to a section (ambiguous, files unidentifiable, verification undefined), skip that section, record it and the reason in the final report, and continue with the remaining sections. Do not stop the whole run for one bad section.
- Finish with a summary: tasks created, sections skipped and why. Do not ask the user to confirm before `develop` runs.

## Template

```md
# <Title>

## Description

<What to do and why. One short paragraph.>

## Files

- `path/to/file`

## Checklist

- [ ] <Verb-first item>
- [ ] <Verb-first item>

## Verification

- Command: `<exact command>` or `none`
- Expect: `exit 0` or `<output contains ...>` or `manual`
- Manual: <what to observe, or `none`>

## Notes

<Constraints, edge cases, and anything the implementer must not change.>
```

## Example

Input: `PLAN.md` section "Add a square function".

Output: `tasks/004-add-square-function.md`

```md
# Add square function

## Description

Add a `square(n)` function that returns `n * n`.

## Files

- `mathutils.py`

## Checklist

- [ ] Add `square(n)` to `mathutils.py`
- [ ] Run the check and confirm `square(3)` returns `9`

## Verification

- Command: `python3 -c "from mathutils import square; assert square(3) == 9"`
- Expect: `exit 0`
- Manual: `none`

## Notes

Do not change other functions.
```

## Stop conditions

Stop and ask the user when:

- there is no description or `PLAN.md` section,
- the request contains more than one outcome,
- the files to change cannot be identified,
- the verification cannot be defined,
- an existing task already covers the request.

Do not implement the task. Do not create more than one task file, except in bulk mode.

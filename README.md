# codex-review-loop

This repository now contains only the skill implementation for a main-session review loop workflow.

## Contents

- `skills/main-session-review-loop/`

## Purpose

Use the `main-session-review-loop` skill when you want:

- the current Codex conversation to remain the primary implementation session
- review to be performed by a sub-agent
- a `code -> review -> code` workflow with a configurable maximum number of review/fix rounds
- early stop when the reviewer returns `NO_FINDINGS`

## Example Prompt

```text
Use the main-session-review-loop skill.
Complete this task in the current main session: <your task>.
Loop up to 2 times. Stop early on NO_FINDINGS.
```

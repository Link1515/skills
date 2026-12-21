---
name: write-conventional-commit
description: Write a short, single-line English Conventional Commit message when the user requests a commit message for completed code changes.
---

## Determine the main change

- Use the current conversation as the primary source of truth. Identify the main completed outcome from the user request, implemented work, and final result.
- Use raw diffs, when available, to confirm details rather than list changes. If emphasis differs, prioritize the main completed outcome established by the conversation, provided it is supported by the final state.
- Select one dominant intent and the most appropriate commit type. Ignore secondary edits unless necessary to identify the main change.

## Output format

`<type>: <subject>`

## Strict output constraints

- Output exactly one line containing only the commit message, without quotes, Markdown, body, footer, or explanation.
- Use English and an imperative verb. Use lowercase except where proper nouns, acronyms, or code symbols require otherwise. Do not end with a period.
- Aim for 50 characters or fewer for the entire line, including the type, colon, and space. Never exceed 72 characters.
- Prefer a subject of 3-7 words. Use the shortest wording that remains accurate and specific.
- Express one main change as a verb and object, adding a qualifier only when essential to distinguish the change.
- Describe the outcome, not the implementation steps. Omit secondary changes, rationale, benefits, file paths, file counts, and line counts unless essential to identify the outcome.
- Do not join separate changes using conjunctions, commas, or semicolons. Summarize their shared intent instead.
- Avoid redundant or vague wording such as "update code to", "add support for" when a shorter verb works, and "improve overall functionality".

## Allowed types

- feat: new feature or behavior
- fix: bug fix
- refactor: code change that neither fixes a bug nor adds a feature
- perf: performance improvement
- docs: documentation only
- test: adding or updating tests
- build: build system, dependencies, packaging, or tooling changes
- ci: CI/CD changes
- chore: maintenance or minor non-functional changes

## Examples

| Too verbose | Preferred |
| --- | --- |
| feat: add support for exporting reports in CSV format with new UI controls | feat: enable CSV report exports |
| fix: update token validation logic to prevent expired tokens from being accepted | fix: reject expired tokens |
| refactor: simplify authentication service by extracting helper functions and removing duplicated code | refactor: simplify authentication service |
| perf: optimize database queries and reduce loading time for the dashboard | perf: speed up dashboard queries |
| docs: update the README with detailed instructions for configuring the application locally | docs: clarify local setup |

## Final check

Before responding, silently verify the candidate is accurate, uses an allowed type, expresses one main intent, and fits on one line within 72 characters (preferably 50). If it is longer or contains unnecessary words, rewrite it more concisely and check again. Never truncate words or remove essential meaning merely to meet the preferred length. Return only the final message.

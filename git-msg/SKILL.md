---
name: git-msg
description: Generate an English Conventional Commit message from a provided git diff.
---

Based on the provided git diff, write exactly one Conventional Commit message in English.

## Guidelines

- Infer the commit intent from the actual diff content
- Prioritize the main developer-intent outcome over raw edit descriptions

## Output format

`<type>: <subject>`

## Output constraints

- Output exactly one line
- Output only the commit message
- Use English
- Use lowercase for type and subject unless proper nouns, acronyms, or code symbols require otherwise
- Use imperative mood
- Prefer 50 characters or fewer for the entire commit message, including the type, colon, and space
- Never exceed 72 characters in total, including the type, colon, and space
- Prioritize clarity and specificity over brevity within the hard limit; exceed 50 characters only when needed to preserve essential meaning
- Do not end with a period
- Describe only the primary intent; omit secondary changes, redundant words, and unnecessary implementation details
- Do not mention file counts, line counts, or low-level implementation details unless essential

## Final check

Before output, count the characters in the complete message. If it exceeds 72 characters, rewrite it and check again until it fits. If it exceeds 50 characters, shorten it only if clarity and specificity are preserved. Never truncate words or add an explanation.

## Examples

- Prefer: `fix: handle expired sessions`
- Accept when needed for clarity: `fix: prevent race conditions during concurrent token refresh`
- Avoid (too vague): `fix: handle errors`
- Avoid (too long): `fix: improve session handling by checking expiration before processing requests`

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

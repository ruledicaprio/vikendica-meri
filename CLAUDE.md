# Working rules

## Dual loop (middleware)

This file is **#CORE**. The dual-loop operating model (Loop 1 task, Loop 2 meta) is **#MIDDLEWARE**:
`$PROJECTS_ROOT\dsh-router\workspace\agent-protocol\DUAL_LOOP.md`. Read it at the start of every session.
Where the two conflict, this file wins.

## Rules

- Make the smallest change that does what was asked. Leave adjacent code, comments and formatting alone, and match the existing style.
- Add no features, abstractions or configuration that were not requested.
- Remove imports, variables and functions that your own change made unused. Mention other dead code; delete it only when asked.
- If a request has more than one reasonable reading and the difference matters, ask. If a simpler approach exists, say so.
- For a bug fix, write a test that reproduces the bug first. For a refactor, run the tests before and after.

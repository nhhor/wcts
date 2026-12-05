# Skills

Reusable capabilities and when to reach for them. Skills are invoked with the Skill tool, or by the user as `/name`.

## Use for this repo
| Situation | Skill |
|---|---|
| Fixing a bug where the cause isn't obvious | `engineering:debug` |
| Reviewing a change before it's committed | `code-review` (default level) |
| Cleaning up code after a fix lands | `simplify` |
| Launching the app to see a change working | `run` |
| Deciding how to test something (no test suite exists yet) | `engineering:testing-strategy` |
| Writing or updating README / docs | `engineering:documentation` |
| Checking before a deploy | `engineering:deploy-checklist` |
| Auditing code health / refactor priorities | `engineering:tech-debt` |

## Rules for skills
- Use a skill when the task clearly matches it; don't force one onto a quick task.
- `code-review` levels `max` and `ultra` only when the user asks for them.
- Never use `schedule` or `loop` to set up recurring work unless the user asks.

## Project-specific skills
None yet. If a workflow repeats three or more times (for example "fix the next task in `BUGFIX_PLAN.md`"), propose turning it into a skill in `.claude/skills/<name>/SKILL.md` and record it here.

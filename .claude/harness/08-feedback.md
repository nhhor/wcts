# Feedback Mechanism

How the harness gets shaped over time. The harness is meant to change: every correction from the user is a chance to make the next session better.

## Loop
1. **Notice.** A signal arrives: the user corrects something, rejects an approach, repeats an instruction, or says something worked well.
2. **Propose.** At the end of the reply, suggest one specific harness edit: which file, and the exact line to add, change, or remove.
3. **Apply on approval.** Edit the harness file only after the user agrees. Never edit the harness silently.
4. **Log it.** Add a row to the change log below.

## Where each kind of feedback goes
| Feedback | File |
|---|---|
| "Always / never do X" | `01-rules.md` |
| How the user likes answers, questions, or plans | `02-interface.md` |
| A fact about the project, or a decision made | `03-context.md` |
| A repeated workflow | `04-skills.md` (and maybe a new skill) |
| Delegation went wrong (too many or too few agents) | `05-subagents.md` |
| A tool connection changed | `06-mcp-servers.md` |
| Something that should be enforced automatically | `07-hooks.md` |

## Upkeep
- If two harness files disagree, follow the precedence in `CLAUDE.md` and propose a fix.
- When a fact in `03-context.md` goes stale (e.g. a `BUGFIX_PLAN.md` task gets done), propose updating it.
- The user can say "review the harness" at any time: read every file, list stale, conflicting, or unused entries, and propose edits.
- Keep files short. Everything here is loaded into every session, so wordy entries cost context on every prompt.

## Change log
| Date | File | Change | Reason |
|---|---|---|---|
| 2026-11-13 | all | Harness created with 8 categories | User request |

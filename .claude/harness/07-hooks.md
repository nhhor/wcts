# Hooks

Scripts that run automatically on events (before/after a tool call, at session start, when Claude stops).
Hooks only run when configured in `.claude/settings.json`; **this file documents them, it doesn't run them.**

## Active hooks
None configured yet.

## Proposed hooks
Each needs the user's approval before it goes into `.claude/settings.json`. Configure with the `update-config` skill.

| # | Event | What it does | Why |
|---|---|---|---|
| H1 | `PostToolUse` on `Edit`/`Write` of `src/**` | Run `npm run type-check` and show errors | Catch type errors right after each edit (Rules: type-check after editing source). |
| H2 | `PreToolUse` on `Bash` matching `npm run deploy` or `deploy.sh` | Block, with the message "deploy needs explicit user approval" | Deploy force-pushes to the public site (Rules: Git and deploy). |
| H3 | `PreToolUse` on `Bash` matching `npm run lint` / `npm run format` | Ask before running | Both rewrite files. |
| H4 | `Stop` | Remind to log feedback in `08-feedback.md` if the user corrected anything this session | Keeps the feedback loop going. |

## Rules
- A hook's message counts as user feedback: act on it, don't work around it.
- When a hook is added, removed, or changed, move it between "Active" and "Proposed" here and record it in `08-feedback.md`.

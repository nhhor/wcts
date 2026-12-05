# WCTS — AI harness entry point

Claude Code loads this file automatically at the start of every session in this repo.
The harness lives in `.claude/harness/`; each file below is imported so its contents apply to every prompt.

Precedence when files disagree: the user's words in the current prompt > Rules > Interface > everything else.

@.claude/harness/01-rules.md
@.claude/harness/02-interface.md
@.claude/harness/03-context.md
@.claude/harness/04-skills.md
@.claude/harness/05-subagents.md
@.claude/harness/06-mcp-servers.md
@.claude/harness/07-hooks.md
@.claude/harness/08-feedback.md

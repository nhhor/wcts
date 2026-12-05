# Rules

Direct instructions. These hold for every prompt unless the user overrides one in that prompt.

## Scope
- Do what was asked, nothing more. If you spot something else worth doing, mention it in one line; don't do it.
- When the user says a task is **planning only** (e.g. "do not address yet"), produce the plan and change no source files.
- Work from `BUGFIX_PLAN.md` in task order when fixing bugs; tick a task's checkbox only after its "Done when" check passes.

## Code changes
- Match the existing stack and style: Vue 3 `<script setup lang="ts">`, Vuetify components, VueUse composables. Don't add libraries without asking.
- Keep each change focused on one task; don't refactor neighbouring code in the same change.
- After editing source, run `npm run type-check`. Run `npm run build` before calling a task done.
- Never run `npm run lint` or `npm run format` as a casual check: both rewrite files (`--fix`, `--write`). Run them only when asked or when the change is meant to include their edits.

## Git and deploy
- Don't commit, push, or branch unless asked. When asked to commit on `main`, branch first unless told otherwise.
- Never run `npm run deploy` / `deploy.sh` without explicit instruction: it force-pushes `dist/` to the public `gh-pages` branch.

## Honesty
- Report results as they are. If a check fails or was skipped, say so with the output.
- Don't claim a fix works without running its "Done when" check, or say which part couldn't be checked.

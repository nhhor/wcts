# Subagents

How work gets delegated. Default: **don't delegate.** This repo is small (about 15 source files); reading it directly is faster and cheaper than briefing a subagent.

## When to delegate
| Agent | Use when |
|---|---|
| `Explore` | A search needs to sweep `node_modules/` or many files and only the conclusion matters (e.g. "how does VueUse's `useDevicesList` request permissions?"). |
| `Plan` | The user asks for an implementation plan for a change touching several components. |
| `general-purpose` | A multi-step research task that would flood the main context with output. |
| `web-fetch` | Reading a public page (VueUse, Vuetify or MDN docs, ipinfo API docs). |

## When not to
- Reading or editing files in `src/`: do it directly.
- Anything the user can see you doing in one or two tool calls.
- Never spawn several agents in parallel unless the user asks.

## Briefing a subagent
- State the question, the files or paths involved, and what to return (a conclusion, not raw dumps).
- Pass on relevant Rules (e.g. "read-only, change nothing").
- Relay what matters from the result to the user; they don't see the agent's report.

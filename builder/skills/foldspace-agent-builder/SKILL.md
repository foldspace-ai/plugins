---
name: foldspace-agent-builder
description: Build an agent experience inside a customer's web or mobile app — actions, task agents, navigation routes, and the handler code behind them. Use for any Foldspace build, from an empty tenant to a verified, published experience.
---

# Building a Foldspace agent experience

**The build rules live in the harness, not here.** Every scaffolded project's
`CLAUDE.md` imports `node_modules/@foldspace_npm/harness/CLAUDE.md`, and that
file is the playbook: connection check, the L0–L2 ladder, finding the call
yourself, the six gates, publishing, generations, test mode. It ships with the
CLI it describes and `foldspace upgrade` keeps it current — in every editor,
not only Claude Code.

Nothing from it is repeated on this page on purpose. A second copy drifts, and
when the two disagree **the harness wins**.

## If there is no harness project yet

Follow <https://foldspace.ai/agents.md>: connect the tools, confirm the account,
`init`, build. Then open the scaffolded folder — its `CLAUDE.md` takes over.

## What this plugin adds

| | |
|---|---|
| **Two MCP servers** — `foldspace`, `foldspace-docs` | Declared in `.mcp.json`. The plugin can declare `foldspace`; only the human can approve its sign-in (`/mcp` → **foldspace** → browser) |
| `references/` | Depth the manual points at, below |

Reading the customer's app is `foldspace observe`, in the harness: it reads the
test window the human signed in to.

## Mobile apps (iOS / Android)

When the agent also runs in the customer's mobile app (Foldspace mobile SDK),
the same folder actions run there with no web page behind them: API calls
with a token from the app's `getAuthToken` host function, no DOM. Each action
declares where it runs (`export const platforms`), and Agent Studio gets the
same list through `create_action` / `update_action`. The rules are in the
harness `CLAUDE.md`, section **Native targets**.

Installing the SDK in the app (dependency, `start`, mic, Siri): the
`foldspace-mobile` skill.

## References

| Reference | When |
|---|---|
| `references/local-loop.md` | running the harness; what will mislead you |
| `references/navigation.md` | **read before creating any route** |
| `references/generations.md` | changing anything already live |
| `references/test-mode.md` | a tenant with real users |

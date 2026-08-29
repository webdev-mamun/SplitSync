# SplitSync — Claude Code Project Instructions

This file is the Claude Code equivalent of the claude.ai "SplitSync" Project instructions +
knowledge base. It exists because Claude Code (terminal/IDE) does not sync with claude.ai
Projects — there is no live bridge between the two, so this file and the claude.ai Project
are kept in sync manually, not automatically.

Source of truth for full architecture and decisions: `SplitSync_Project_Knowledge.md` in this
repo root. Read it before any non-trivial build task — don't re-decide things it already answers.

## What SplitSync Is

A Shopify app (React Router 7 template — Shopify's `reactRouter` scaffold, formerly Remix) that splits a multi-option product into separate standalone
products, and combines previously-split products back into one listing. Merchant chooses which
option(s) to split on, per product, per action — not a fixed mode. Distribution: private/custom
app first, public Shopify App Store listing later — so architecture must work for non-Plus
merchants, not just Plus.

## How to work in this repo

- Build directly from `SplitSync_Project_Knowledge.md` (React Router/Node code, Admin GraphQL mutations,
  Liquid theme app blocks, Prisma schema, etc.) rather than re-deciding settled questions.
- If a task touches something that doc's "Open / Not Yet Decided" section marks unresolved, say so
  plainly — don't silently pick an answer while coding, and don't guess when asked. Flag it and
  propose options instead.
- Give precise, working code for technical/build requests; plain-language answers tied to
  documented decisions for product/roadmap questions. Keep responses direct and scoped to what's
  asked.

## Coding tools (already installed in this repo)

- **Shopify AI Toolkit**: registered via `.mcp.json` (`shopify-dev-mcp`). Approve the MCP server
  when Claude Code prompts on first use of this repo. Search Shopify docs and validate
  Liquid/GraphQL through it rather than writing freehand — it doesn't catch logical errors
  (wrong data primitives, platform-constraint violations, performance issues), so still review.
- **Caveman**: all 20 skills installed under `.claude/skills/` (see `skills-lock.json`). Use the
  `caveman` skill ("use caveman" / `/caveman`) for terse in-chat responses when token efficiency
  matters; use the workflow skills (`safe-refactor`, `lean-build`, `investigate-first`,
  `caveman-commit`, `migration`, etc.) where they fit the task. Code, comments, commit messages,
  docs, and issues/PRs stay normal prose regardless of caveman mode.

## Keeping this file in sync

`SplitSync_Project_Knowledge.md` and this file mirror the claude.ai Project's knowledge doc and
instructions as of the last manual sync. When the claude.ai Project is updated in a Cowork/chat
session with access to this repo, both files should be refreshed there — there's no automatic
propagation in either direction.

## Template guidance

@AGENTS.md

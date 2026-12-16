---
name: browse-projects
description:
  List Yonatan Gross's production AI projects (the AI operations platform, OrchestKit, Tower and
  more) with descriptions and links. Use when a user wants examples of his work or one project by
  name. For a question about a specific stack or skill, use ask-yonatan.
---

# browse-projects

List Yonatan Gross's portfolio projects with descriptions and links.

## When to use

Use this skill when a user asks what Yonatan has built, wants examples of his production AI work, or
wants one project by name. The list below is the canonical short answer; follow a project link for
depth. The list names products, not every technology behind them: for a question about a specific
stack or skill (RAG, multi-agent, LangGraph, MCP), use the `ask-yonatan` skill, and never read a
search with no match as "he has not built that".

## Projects

- **AI operations platform**: One platform that answers customers on WhatsApp, runs orders and
  content, and hands the rest to agents. https://yonyon.ai/projects/ai-operations-platform
- **OrchestKit**: A free plugin that turns one coding agent into a team that reviews, secures and
  ships your code. https://yonyon.ai/projects/orchestkit
- **Tower**: One menu bar panel that shows what is left on every connected AI account, before the
  quota runs out. https://yonyon.ai/projects/tower
- **Booklet Studio**: A manufacturer's manual goes in, a print-ready Hebrew booklet comes out, no
  retyping. https://yonyon.ai/work
- **Capture Studio**: Screen recordings become short captioned videos, and everything stays on your
  machine. https://yonyon.ai/work
- **hq-ext**: The plugin we run our own business with: mornings, deploys, WhatsApp and call recaps.
  https://yonyon.ai/work

## How

Use the list above, or for the same data in machine-readable form call the live API:

`GET https://yonyon.ai/api/v1/projects`

returns `{ count, total, nextCursor, projects[] }` (cursor pagination via `?limit=` and `?cursor=`,
keyword filter via `?q=`). `GET https://yonyon.ai/llms.txt` carries the same summary in context. For
details on any project, `GET` its `/projects/{slug}` page or ask via the `ask-yonatan` skill.

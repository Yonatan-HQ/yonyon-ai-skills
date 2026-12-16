# yonyon-ai-skills

Agent skills by [yonyon.ai](https://yonyon.ai) (Yonatan Gross). Each skill is backed by a public, unauthenticated endpoint on the site. The same skills are served at [yonyon.ai/.well-known/agent-skills](https://yonyon.ai/.well-known/agent-skills/index.json).

## Install

```sh
npx skills add Yonatan-HQ/yonyon-ai-skills
```

Add `--skill <name>` to install one. Works with any agent that reads SKILL.md files (Claude Code, Codex, Cursor and others).

## Skills

- `agent-ready-scan`: check any business website for AI-agent readiness and get plain-language fixes. Free. Uses the public MCP server at `https://yonyon.ai/api/mcp`.
- `ask-yonatan`: grounded answers about Yonatan's work, projects, services and fit. Uses `POST https://yonyon.ai/ask`.
- `book-intro-call`: book a free 15-minute intro call. Opens `https://cal.com/yonyon`.
- `browse-projects`: list his production AI projects with links. Uses `GET https://yonyon.ai/api/v1/projects`.
- `offers-and-checkout`: list what is for sale with current prices and give the link for the next step. Never charges. Uses the MCP server at `https://yonyon.ai/mcp`.
- `yonyon-ai-tools`: which tool to call on the yonyon.ai MCP server, and in what order. Uses `https://yonyon.ai/api/mcp`.

Endpoints are public and rate-limited to 10 requests per IP per minute. No key is needed.

## License

MIT. See [LICENSE](LICENSE).

More: https://yonyon.ai

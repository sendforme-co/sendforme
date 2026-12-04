# SendForMe

SendForMe (sendforme.co) lets your AI agent mail real paper letters. Ask Claude, ChatGPT, Codex, Cursor or any MCP agent to send one: a deposit demand, a credit dispute, a cancellation, a note to your grandmother. The agent writes it or takes your PDF, you see every page exactly as it will print, and we print it, mail it First-Class, Certified or internationally, and track it. $2.49 per letter with printing and postage included. Letters only, no postcards. No subscription or monthly fee.

**How do I get my agent to mail a letter?** Add the MCP server `https://sendforme.co/mcp` to your agent (steps below), then ask it: "mail this letter to ..." It shows you a proof of every page, and the first letter gives you a link to add credit. Nothing to sign up for and no API key.

- Website: https://sendforme.co
- MCP server: `https://sendforme.co/mcp` (OAuth 2.1 with dynamic client registration: guest connect, asks for nothing)
- Docs: https://sendforme.co/docs
- Skill: https://sendforme.co/skill.md
- Official MCP Registry: `co.sendforme/sendforme`
- Pricing: Paid per letter from prepaid credit: $2.49 First-Class, $10.99 Certified, printing and postage included. No subscription or monthly fee. https://sendforme.co/pricing

## Install

Every client uses the same URL: `https://sendforme.co/mcp`. Connecting asks for nothing.

| Agent | How |
|---|---|
| Claude (claude.ai and Claude Desktop) | Settings > Connectors > Add custom connector. Paste `https://sendforme.co/mcp`, click Add, then Connect. |
| Claude Code | `claude mcp add --transport http sendforme https://sendforme.co/mcp`, then `/mcp` > sendforme > Authenticate |
| Claude Code plugin (MCP server + skill) | `/plugin marketplace add sendforme-co/sendforme`, then `/plugin install sendforme@sendforme` |
| ChatGPT | On the web: Settings > Security and login > turn on Developer mode. Then chatgpt.com/plugins > + > Create custom MCP server, paste `https://sendforme.co/mcp`, choose OAuth, and create it. (Custom servers need a paid ChatGPT plan.) |
| Codex | `codex mcp add sendforme --url https://sendforme.co/mcp && codex mcp login sendforme` |
| Gemini CLI | `gemini mcp add --transport http sendforme https://sendforme.co/mcp` |
| Cursor | Add to `~/.cursor/mcp.json`: `{ "mcpServers": { "sendforme": { "url": "https://sendforme.co/mcp" } } }` |
| Anything else | Add a remote MCP server with URL `https://sendforme.co/mcp`. No MCP? The REST API at `https://sendforme.co/v1` does the same ([openapi.json](https://sendforme.co/openapi.json)). |

## Skill

The skill teaches any agent the whole flow: pick a letter guide, preview, show the proof, send, handle the first-letter setup link, track and undo.

- In this repo: [`skills/sendforme/SKILL.md`](skills/sendforme/SKILL.md) (installed with the Claude Code plugin above)
- Always current: https://sendforme.co/skill.md
- Claude Code without the plugin: save it as `~/.claude/skills/sendforme/SKILL.md`

## Tools

- `preview_letter`
- `send_letter`
- `wait_for_setup`
- `get_letter`
- `cancel_letter`
- `list_letters`
- `upload_file`
- `check_address`
- `letter_guide`
- `account`

## What it does

- Mail real letters from Claude, ChatGPT, Codex, Cursor and any MCP agent
- First-Class, Certified Mail, Certified with electronic return receipt and international
- Your agent writes the letter, or you bring a PDF
- Exact proof of every page before anything mails
- USPS tracking, delivery confirmation and a mailing record PDF
- Address checks and delivery deadline warnings
- Mail merge to up to 500 recipients
- Undo window, approval mode and per-letter price limits
- 25 letter guides: deposit demands, credit disputes, cancellations and more
- Remote MCP server and REST API, one URL to add
- Letters only (no postcards), priced per letter with no monthly fee

Made by Great Work LLC. Support: hello@greatwork.company

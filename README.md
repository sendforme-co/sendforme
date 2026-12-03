# SendForMe

SendForMe (sendforme.co) lets your AI agent mail real paper letters. Ask Claude, ChatGPT, Codex, Cursor or any MCP agent to send one: a deposit demand, a credit dispute, a cancellation, a note to your grandmother. The agent writes it or takes your PDF, you see every page exactly as it will print, and we print it, mail it First-Class, Certified or internationally, and track it. $2.49 per letter with printing and postage included. Letters only, no postcards. No subscription or monthly fee.

- Website: https://sendforme.co
- MCP server: `https://sendforme.co/mcp` (OAuth 2.1 with dynamic client registration (guest connect, asks for nothing))
- Docs: https://sendforme.co/docs
- Official MCP Registry: `co.sendforme/sendforme`
- Pricing: Paid per letter from prepaid credit: $2.49 First-Class, $10.99 Certified, printing and postage included. No subscription or monthly fee. https://sendforme.co/pricing

## Install

| Agent | How |
|---|---|
| Claude | Add a custom connector with `https://sendforme.co/mcp` |
| Claude Code | `claude mcp add --transport http sendforme https://sendforme.co/mcp` |
| Codex | `codex mcp add sendforme --url https://sendforme.co/mcp` |
| Gemini CLI | `gemini mcp add --transport http sendforme https://sendforme.co/mcp` |
| Cursor and others | Add a remote MCP server with URL `https://sendforme.co/mcp` |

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

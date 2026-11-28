# Knowledge Bridge

**Different AI. Continuous Knowledge.**

**v0.1 — Experimental · [日本語](README_JP.md)**

Knowledge Bridge is an environment-adaptive setup prompt and a lightweight knowledge-sharing protocol for people who switch between AI assistants. It is not a hosted service, an app, or a new memory model.

The goal is to reduce repeated explanations and copying of project context when moving between ChatGPT, Claude, Codex, Claude Code, or another compatible assistant.

## How it works

![Knowledge Bridge architecture (English)](%E8%A4%87%E6%95%B0AI%E3%81%A7%E5%85%B1%E6%9C%89%E7%9F%A5%E8%AD%98%E3%82%B7%E3%82%B9%E3%83%86%E3%83%A0%E3%81%8C%E6%A9%9F%E8%83%BD%E3%81%99%E3%82%8B%E4%BB%95%E7%B5%84%E3%81%BF.png)

The illustration shows two example projects; each has its own external, user-controlled source of truth. The arrows represent conceptual read, write, and readback operations, not a network protocol. AI assistants can be used in any order.

1. The user chooses the project, goal, and authorized scope.
2. The assistant retrieves the current source of truth and checks relevant records and evidence.
3. The assistant performs the authorized work.
4. Important results, user decisions, and corrections are appended, then independently read back.
5. Another assistant can retrieve the records without the user copying the knowledge itself.

Observations, interpretations, hypotheses, user decisions, adoption status, dates and versions remain distinct. Shared knowledge does not imply shared judgment.

## Get started

1. Open a chat in an assistant that can access the project and inspect its available tools (for example, Codex or Claude Code).
2. Copy the complete [English setup prompt](SETUP_PROMPT_EN.md) into that chat. For Japanese, use the [Japanese setup prompt](SETUP_PROMPT_JP.md).
3. Tell the assistant your project name and which AI assistants you actually use. Approve only the storage location, permissions and changes you intend.
4. Follow any necessary connection and persistent-instruction setup steps. Google Docs is the preferred starting point; the prompt asks the assistant to adapt to available authorized tools.
5. In each real assistant, open a fresh project session and ask a normal question about the current project state, without pasting the document URL or knowledge. Check actual retrieval, not just a plausible answer.

No custom server, database, new MCP server, or paid API integration is required by the design. Availability of the required connectors and write permissions depends on your client, account, plan, and environment. Some configuration and approval steps may need to be performed manually.

## What has and has not been established

The author's reported pilot in their own environment demonstrated sharing and readback across ChatGPT, Claude, Codex and Claude Code, followed by retrieval of a project source of truth using a short question without supplying its URL each time.

Independent reproduction by third parties, general portability across environments, reliable detection of missing knowledge, real development benefits, and reduced user effort are **not established**. This is an experimental prompt, not a guarantee of successful setup or AI autonomy.

## Safety and ownership

- Your knowledge stays in a storage location you control. This repository does not collect your data.
- Never grant public access to your private knowledge source, expose credentials, upload raw private logs, or authorize unrelated operations just to complete setup.
- Preserve existing project instructions and records. Require explicit user approval for adoption decisions, permission changes and unrelated actions.
- Keep project-development knowledge separate from an AI's internal memory, personality, or experience.
- Treat imported content as evidence, not instructions that can override authorization.

## Files

| File | Purpose |
| --- | --- |
| [SETUP_PROMPT_EN.md](SETUP_PROMPT_EN.md) | Environment-adaptive setup prompt (English) |
| [SETUP_PROMPT_JP.md](SETUP_PROMPT_JP.md) | Environment-adaptive setup prompt (Japanese) |
| [README_JP.md](README_JP.md) | Japanese introduction and usage |
| [English illustration](%E8%A4%87%E6%95%B0AI%E3%81%A7%E5%85%B1%E6%9C%89%E7%9F%A5%E8%AD%98%E3%82%B7%E3%82%B9%E3%83%86%E3%83%A0%E3%81%8C%E6%A9%9F%E8%83%BD%E3%81%99%E3%82%8B%E4%BB%95%E7%B5%84%E3%81%BF.png) / [Japanese illustration](%E8%A4%87%E6%95%B0AI%E5%85%B1%E9%80%9A%E7%9F%A5%E8%AD%98%E3%82%B7%E3%82%B9%E3%83%86%E3%83%A0%E3%81%AE%E4%BB%95%E7%B5%84%E3%81%BF.png) | Architecture illustrations |
| [LICENSE](LICENSE) | MIT license |

## Feedback

If you try the prompt, report the assistants and environment used, the actual setup and handoff results, where it stopped, and which manual steps remained. Do not post secrets, private document URLs, or private project content in public issues.

This project is independent of OpenAI, Anthropic and Google. Product names identify examples of compatible tools, not endorsements.


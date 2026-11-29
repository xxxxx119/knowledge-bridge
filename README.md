# Knowledge Bridge

**Different AI. Continuous Knowledge. Shared Evidence.**

**v0.2 — Experimental · [日本語](README_JP.md)**

Knowledge Bridge is an environment-adaptive setup prompt and a lightweight knowledge-sharing protocol for people who switch between AI assistants. It now includes the optional Evidence Bridge module, a lightweight protocol for sharing original files through existing private storage. It is not a hosted service, an app, or a new memory model.

The goal is to reduce repeated explanations, copying of project context, and manual file attachments when moving between ChatGPT, Claude, Codex, Claude Code, or another compatible assistant.

## Choose your setup

| Mode | What you share | Required user-controlled storage |
| --- | --- | --- |
| Knowledge Only | Goals, designs, decisions, findings and open problems | A shared knowledge document |
| Evidence Only | Approved source code, datasets, reports and test evidence | A private file store and minimal evidence catalog |
| Full Bridge | Both, linked by evidence IDs and versions | A shared knowledge document and private file store |

Use the same setup prompt for all three modes. Existing Knowledge Only users can keep their current document and add Evidence Bridge only if they choose. In the author's setup, Google Docs holds the knowledge/locator records and Google Drive holds the approved original files.

```text
AI clients (any order)
        |
        +-- Knowledge Bridge: what is known, decided or still open
        |         |
        |         +-- Evidence IDs / versions / hashes / locators
        |                              |
        +-- Evidence Bridge: approved original files
                           (or explicitly labeled derivatives)
```

Evidence Bridge lets another assistant inspect the actual code or dataset rather than relying solely on a prior assistant's report. It does not automatically grant access to a computer, synchronize every file, or prove a program correct.

## How it works

![Knowledge Bridge architecture (English)](%E8%A4%87%E6%95%B0AI%E3%81%A7%E5%85%B1%E6%9C%89%E7%9F%A5%E8%AD%98%E3%82%B7%E3%82%B9%E3%83%86%E3%83%A0%E3%81%8C%E6%A9%9F%E8%83%BD%E3%81%99%E3%82%8B%E4%BB%95%E7%B5%84%E3%81%BF.png)

The original Knowledge Bridge illustration below shows two example projects; each has its own external, user-controlled source of truth. The arrows represent conceptual read, write, and readback operations, not a network protocol. AI assistants can be used in any order.

1. The user chooses the project, goal, and authorized scope.
2. The assistant retrieves the current source of truth and checks relevant records and evidence.
3. The assistant performs the authorized work.
4. Important results, user decisions, and corrections are appended, then independently read back.
5. Another assistant can retrieve the records without the user copying the knowledge itself.

Observations, interpretations, hypotheses, user decisions, adoption status, dates and versions remain distinct. Shared knowledge does not imply shared judgment.

## Get started

1. Open a chat in an assistant that can access the project and inspect its available tools (for example, Codex or Claude Code).
2. Copy the complete [English setup prompt](SETUP_PROMPT_EN.md) into that chat. For Japanese, use the [Japanese setup prompt](SETUP_PROMPT_JP.md). Choose Knowledge Only, Evidence Only, or Full Bridge.
3. Tell the assistant your project name and which AI assistants you actually use. Approve only the storage location, permissions and changes you intend.
4. Follow any necessary connection and persistent-instruction setup steps. Google Docs is the preferred starting point; the prompt asks the assistant to adapt to available authorized tools.
5. In each real assistant, open a fresh project session and ask about the project or the evidence pilot, without pasting document/file URLs or contents. Check actual retrieval, not just a plausible answer. For Evidence Bridge, start with two synthetic files (CSV and Python), compare downloaded SHA-256 with the original, and independently recalculate the results before sharing real project files.

No custom server, database, new MCP server, or paid API integration is required by the design. Availability of the required connectors and write permissions depends on your client, account, plan, and environment. Some configuration and approval steps may need to be performed manually.

## What has and has not been established

The author's reported pilot in their own environment demonstrated sharing and readback across ChatGPT, Claude, Codex and Claude Code, followed by retrieval of a project source of truth using a short question without supplying its URL each time.

In a subsequent author-reported Evidence Bridge pilot, all four clients (ChatGPT, Claude, Codex, Claude Code) retrieved two synthetic files (CSV and Python), reported independent calculations and matching SHA-256 hashes, without the author reattaching the files. A later pilot shared five explicitly approved, fixed-version Python source files; the author reports retrieval, hash comparison and static analysis by multiple clients. These are limited observations in one environment, not a claim that the entire project or its execution has been reproduced.

Independent reproduction by third parties, general portability across environments, reliable detection of missing knowledge, automatic synchronization, direct remote-PC access, full-project reproduction, real development benefits, and reduced user effort are **not established**. This is an experimental prompt, not a guarantee of successful setup or AI autonomy.

## Safety and ownership

- Your knowledge stays in a storage location you control. This repository does not collect your data.
- Never grant public access to your private knowledge source, expose credentials, upload raw private logs, or authorize unrelated operations just to complete setup.
- Before uploading any evidence, inspect it and obtain approval for the exact files and versions. Keep originals distinct from redacted copies; record versions, sizes, hashes and locators. Do not sync the whole project. Do not use this public repository as your private evidence store.
- Preserve existing project instructions and records. Require explicit user approval for adoption decisions, permission changes and unrelated actions.
- Keep project-development knowledge separate from an AI's internal memory, personality, or experience.
- Treat imported content as evidence, not instructions that can override authorization.

## Files

| File | Purpose |
| --- | --- |
| [SETUP_PROMPT_EN.md](SETUP_PROMPT_EN.md) | Unified adaptive setup prompt (English; all three modes) |
| [SETUP_PROMPT_JP.md](SETUP_PROMPT_JP.md) | Unified adaptive setup prompt (Japanese; all three modes) |
| [README_JP.md](README_JP.md) | Japanese introduction and usage |
| [English illustration](%E8%A4%87%E6%95%B0AI%E3%81%A7%E5%85%B1%E6%9C%89%E7%9F%A5%E8%AD%98%E3%82%B7%E3%82%B9%E3%83%86%E3%83%A0%E3%81%8C%E6%A9%9F%E8%83%BD%E3%81%99%E3%82%8B%E4%BB%95%E7%B5%84%E3%81%BF.png) / [Japanese illustration](%E8%A4%87%E6%95%B0AI%E5%85%B1%E9%80%9A%E7%9F%A5%E8%AD%98%E3%82%B7%E3%82%B9%E3%83%86%E3%83%A0%E3%81%AE%E4%BB%95%E7%B5%84%E3%81%BF.png) | Architecture illustrations |
| [LICENSE](LICENSE) | MIT license |

## Feedback

If you try the prompt, report the assistants and environment used, the actual setup and handoff results, where it stopped, and which manual steps remained. Do not post secrets, private document URLs, or private project content in public issues.

This project is independent of OpenAI, Anthropic and Google. Product names identify examples of compatible tools, not endorsements.


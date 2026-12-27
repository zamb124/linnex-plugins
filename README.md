# [Linnex](https://linnex.io) MCP · Memory, RAG, Wiki, Sync & Flows

Ask your agent to find a contract clause, compare it with a decision in project memory and draft a reply for your team. Choose a collection, memory bank or Wiki page. Review changes in Linnex before they take effect.

> Read this Wiki page and the Sync thread. Draft a reply with a link to the decision.

## Agent skills

- [Project handoff](plugins/portable/skills/linnex-project-handoff/SKILL.md) — recall a decision in a new chat.
- [Contract evidence](plugins/portable/skills/linnex-contract-evidence/SKILL.md) — quote a document and compare it with project memory.
- [Decision reply](plugins/portable/skills/linnex-decision-reply/SKILL.md) — check a Wiki page against a Sync discussion.
- [Catalog evidence](plugins/portable/skills/linnex-catalog-evidence/SKILL.md) — check indexing and cite an exact file version.
- [Task brief](plugins/portable/skills/linnex-task-brief/SKILL.md) — plan assigned tasks around Sync meetings.
- [Task context](plugins/portable/skills/linnex-task-context/SKILL.md) — reconcile a task with project memory.
- [Meeting brief](plugins/portable/skills/linnex-meeting-brief/SKILL.md) — compare times in a mail thread with visible Sync meetings.

[Connection guide](https://linnex.io/documentation/en/mcp/) · [Подключение и примеры](https://linnex.io/documentation/mcp/)

## Connect your agent

Install Linnex once, either from your agent’s plugin catalog or from
[Your agents](https://linnex.io/frontend/api/mcp-oauth/connections) in your Linnex workspace.
For a client that accepts a remote MCP address, use `https://linnex.io/mcp`.
If your company uses its own address, copy the URL from its connection page.

Sign in, check the company and select the actions you want to allow.
Ask your agent to list its permissions with `linnex_help`.
You can [revoke access](https://linnex.io/frontend/api/mcp-oauth/connections) whenever you like.

## Что можно поручить агенту

В новом чате попросите вспомнить дату отгрузки из памяти проекта. Затем попросите
найти срок в договоре по смыслу и привести цитату со страницей. Для поиска по документам
дайте доступ к выбранной коллекции RAG. Для памяти выберите банк Linnex Memory.

Коллега спрашивает в Sync, почему перенесли релиз. Дайте агенту ссылку на страницу Wiki
и ветку обсуждения. Попросите сверить даты и подготовить ответ со ссылкой на решение.
Перед отправкой вы увидите текст и получателя в [Linnex](https://linnex.io).

В разделе [«Свои агенты»](https://linnex.io/frontend/api/mcp-oauth/connections) выберите приложение.
При входе проверьте компанию и укажите, что разрешаете читать.
Для помощника во Flows можно предложить правку инструкции и проверить её на одном вопросе.
Каждое действие, которое меняет данные, вы подтверждаете в Linnex.

## Install · Установка

[Cursor](https://cursor.com/install-mcp?name=linnex&config=eyJ1cmwiOiJodHRwczovL2xpbm5leC5pby9tY3A%2FY29ubmVjdD0xIn0%3D) · [Kiro](https://kiro.dev/launch/mcp/add?name=linnex&config=%7B%22url%22%3A%22https%3A%2F%2Flinnex.io%2Fmcp%22%7D) · [VS Code](https://vscode.dev/redirect?url=vscode%3A%2F%2Fchat-plugin%2Finstall%3Fsource%3Dzamb124%252Flinnex-plugins%26plugin%3Dlinnex) · [VS Code Insiders](https://vscode.dev/redirect?url=vscode-insiders%3A%2F%2Fchat-plugin%2Finstall%3Fsource%3Dzamb124%252Flinnex-plugins%26plugin%3Dlinnex)

| Client · Клиент | Terminal · Терминал |
| --- | --- |
| Codex | `codex plugin marketplace add https://github.com/zamb124/linnex-plugins.git && codex plugin add linnex@linnex-plugins` |
| Claude Code | `claude plugin marketplace add zamb124/linnex-plugins && claude plugin install linnex@linnex-plugins` |
| GitHub Copilot CLI | `copilot plugin marketplace add zamb124/linnex-plugins && copilot plugin install linnex@linnex-plugins` |
| Gemini CLI | `gemini extensions install https://github.com/zamb124/linnex-plugins` |

[Linnex](https://linnex.io) · [Support](https://linnex.io/support) · [Privacy](https://linnex.io/policy) · [Terms](https://linnex.io/terms)

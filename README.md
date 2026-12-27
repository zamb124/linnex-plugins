# [Linnex](https://linnex.io) MCP · Memory, RAG, Wiki, Sync & Flows

Ask your agent to find a contract clause, compare it with a decision in project memory and draft a reply in Sync. Check Wiki, tasks and meetings, compare a store listing with warehouse stock or estimate a pickup route. Choose exactly what the agent can read. Review changes in Linnex before they take effect.

> Read this Wiki page and the Sync thread. Draft a reply with a link to the decision.

## Agent skills

- [Assistant inspect](plugins/portable/skills/linnex-assistant-inspect/SKILL.md) — Проверить версию ассистента Flows. Use to identify a visible company assistant and inspect its revision before a trial.
- [Catalog evidence](plugins/portable/skills/linnex-catalog-evidence/SKILL.md) — Найти цитату в каталоге документов. Use to check indexing and cite a passage from a specific file version in a Documents catalog.
- [Channel brief](plugins/portable/skills/linnex-channel-brief/SKILL.md) — Подвести итоги обсуждений в канале. Summarize decisions and open questions across Sync messages and threads in a single channel.
- [Contract evidence](plugins/portable/skills/linnex-contract-evidence/SKILL.md) — Найти пункт договора с цитатой. Use to answer from a permitted document collection with Linnex RAG and optionally compare the evidence to project memory.
- [Decision reply](plugins/portable/skills/linnex-decision-reply/SKILL.md) — Подготовить ответ по решению в Wiki и обсуждению Sync. Use to verify a team decision against the source before drafting a reply.
- [Document memory](plugins/portable/skills/linnex-document-memory/SKILL.md) — Сверить файл с памятью проекта. Compare an indexed file with a decision in one permitted memory bank.
- [Inbox triage](plugins/portable/skills/linnex-inbox-triage/SKILL.md) — Разобрать входящие без отметки о прочтении. Triage messages in one chosen mailbox without changing read status.
- [Knowledge check](plugins/portable/skills/linnex-knowledge-check/SKILL.md) — Проверить объект по памяти проекта. Use to disambiguate a named entity and verify what project memory records about it.
- [Mail commitments](plugins/portable/skills/linnex-mail-commitments/SKILL.md) — Сверить обещания из писем с задачами. Compare commitments in one mail thread to the user's open Worktracker assignments.
- [Meeting brief](plugins/portable/skills/linnex-meeting-brief/SKILL.md) — Сверить время из переписки с календарём Sync. Use to compare meeting times suggested in a specific mail thread with visible scheduled Sync meetings.
- [Memory sources](plugins/portable/skills/linnex-memory-sources/SKILL.md) — Найти решение в опубликованной памяти. Use to locate a decision in a permitted, versioned memory publication.
- [Pickup route](plugins/portable/skills/linnex-pickup-route/SKILL.md) — Проверить самовывоз и оценить дорогу. Use to check pickup settings and estimate a route between confirmed addresses.
- [Policy review](plugins/portable/skills/linnex-policy-review/SKILL.md) — Проверить регламент по договору. Compare a permitted Wiki policy with versioned contract evidence from RAG.
- [Project handoff](plugins/portable/skills/linnex-project-handoff/SKILL.md) — Восстановить решения проекта в новом чате. Use when handing off a project or recalling the latest agreement from a Linnex Memory bank.
- [Store availability](plugins/portable/skills/linnex-store-availability/SKILL.md) — Сверить предложение витрины с остатком. Use to check a store listing against available warehouse inventory for the same product.
- [Task brief](plugins/portable/skills/linnex-task-brief/SKILL.md) — Сопоставить свои задачи и встречи. Use to plan assigned tasks around scheduled Sync meetings within a given time window.
- [Task context](plugins/portable/skills/linnex-task-context/SKILL.md) — Сверить задачу с решениями в памяти проекта. Use to compare an assigned task with decisions recorded in one authorized project memory bank.
- [Warehouse lookup](plugins/portable/skills/linnex-warehouse-lookup/SKILL.md) — Проверить остаток товара по складам. Compare on-hand and reserved stock for a known product at permitted warehouses.
- [Wiki reference](plugins/portable/skills/linnex-wiki-reference/SKILL.md) — Найти первоисточник в Wiki. Use to locate and quote a company Wiki page with a reference.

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

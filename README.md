# [Linnex](https://linnex.io) MCP · RAG, память проекта и работа с командой

**[Подключить агента](https://linnex.io/documentation/mcp/)** · [English guide](https://linnex.io/documentation/en/mcp/) · [Шаблоны заданий](https://linnex.io/documentation/mcp-prompts/) · [Схемы JSON](https://linnex.io/documentation/mcp-tools.json)

> Найди в договоре срок отгрузки. Сравни его с решением в памяти проекта. Покажи цитату и дату записи.

Для одного договора достаточно доступа к коллекции RAG. Для сравнения выберите ещё и банк памяти.
[Попробовать на примере](https://linnex.io/documentation/mcp-prompts/#contract_compare) · [Инструкция по памяти](https://linnex.io/documentation/memory/mcp/)

Ask your agent to find a contract clause, compare it with a decision in project memory and draft a reply in Sync. Check Wiki, tasks and meetings, compare a store listing with warehouse stock or estimate a pickup route. Choose exactly what the agent can read. Review changes in Linnex before they take effect.

## Подключение · Connect your agent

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

## Выбрать навык · Agent skills

В плагине уже есть все навыки. Если нужен только один, сначала подключите MCP и проверьте доступ.
Из директории проекта можно посмотреть список и установить выбранный навык для своего клиента.

```sh
npx skills add zamb124/linnex-plugins --list
npx skills add zamb124/linnex-plugins --skill linnex-contract-compare
```

### Поиск и чтение

Выберите задачу по названию или откройте пример. Те же задания доступны через `prompts/list`.
Если клиент не показывает шаблоны, скопируйте вопрос из примера в чат.

| Навык | When to use | Задание |
| --- | --- | --- |
| [Проверить версию ассистента Flows](plugins/portable/skills/linnex-assistant-inspect/SKILL.md) | Use to identify a visible company assistant and inspect its revision before a trial. | [Пример](https://linnex.io/documentation/mcp-prompts/#assistant_inspect) |
| [Найти цитату в каталоге документов](plugins/portable/skills/linnex-catalog-evidence/SKILL.md) | Use to check indexing and cite a passage from a specific file version in a Documents catalog. | [Пример](https://linnex.io/documentation/mcp-prompts/#catalog_evidence) |
| [Подвести итоги обсуждений в канале](plugins/portable/skills/linnex-channel-brief/SKILL.md) | Summarize decisions and open questions across Sync messages and threads in a single channel. | [Пример](https://linnex.io/documentation/mcp-prompts/#channel_brief) |
| [Сравнить договор с памятью проекта](plugins/portable/skills/linnex-contract-compare/SKILL.md) | Compare a clause retrieved with Linnex RAG to a dated decision in project memory and cite both sources. | [Пример](https://linnex.io/documentation/mcp-prompts/#contract_compare) |
| [Найти пункт договора с цитатой](plugins/portable/skills/linnex-contract-evidence/SKILL.md) | Use to answer from a permitted document collection with Linnex RAG. | [Пример](https://linnex.io/documentation/mcp-prompts/#contract_evidence) |
| [Подготовить ответ по решению в Wiki и обсуждению Sync](plugins/portable/skills/linnex-decision-reply/SKILL.md) | Use to verify a team decision against the source before drafting a reply. | [Пример](https://linnex.io/documentation/mcp-prompts/#decision_reply) |
| [Сверить файл с памятью проекта](plugins/portable/skills/linnex-document-memory/SKILL.md) | Compare an indexed file with a decision in one permitted memory bank. | [Пример](https://linnex.io/documentation/mcp-prompts/#document_memory) |
| [Разобрать входящие без отметки о прочтении](plugins/portable/skills/linnex-inbox-triage/SKILL.md) | Triage messages in one chosen mailbox without changing read status. | [Пример](https://linnex.io/documentation/mcp-prompts/#inbox_triage) |
| [Проверить объект по памяти проекта](plugins/portable/skills/linnex-knowledge-check/SKILL.md) | Use to disambiguate a named entity and verify what project memory records about it. | [Пример](https://linnex.io/documentation/mcp-prompts/#knowledge_check) |
| [Сверить обещания из писем с задачами](plugins/portable/skills/linnex-mail-commitments/SKILL.md) | Compare commitments in one mail thread to the user's open Worktracker assignments. | [Пример](https://linnex.io/documentation/mcp-prompts/#mail_commitments) |
| [Сверить время из переписки с календарём Sync](plugins/portable/skills/linnex-meeting-brief/SKILL.md) | Use to compare meeting times suggested in a specific mail thread with visible scheduled Sync meetings. | [Пример](https://linnex.io/documentation/mcp-prompts/#meeting_brief) |
| [Найти решение в опубликованной памяти](plugins/portable/skills/linnex-memory-sources/SKILL.md) | Use to locate a decision in a permitted, versioned memory publication. | [Пример](https://linnex.io/documentation/mcp-prompts/#memory_sources) |
| [Проверить самовывоз и оценить дорогу](plugins/portable/skills/linnex-pickup-route/SKILL.md) | Use to check pickup settings and estimate a route between confirmed addresses. | [Пример](https://linnex.io/documentation/mcp-prompts/#pickup_route) |
| [Проверить регламент по договору](plugins/portable/skills/linnex-policy-review/SKILL.md) | Compare a permitted Wiki policy with versioned contract evidence from RAG. | [Пример](https://linnex.io/documentation/mcp-prompts/#policy_review) |
| [Восстановить решения проекта в новом чате](plugins/portable/skills/linnex-project-handoff/SKILL.md) | Use when handing off a project or recalling the latest agreement from a Linnex Memory bank. | [Пример](https://linnex.io/documentation/mcp-prompts/#project_handoff) |
| [Сверить предложение витрины с остатком](plugins/portable/skills/linnex-store-availability/SKILL.md) | Use to check a store listing against available warehouse inventory for the same product. | [Пример](https://linnex.io/documentation/mcp-prompts/#store_availability) |
| [Сопоставить свои задачи и встречи](plugins/portable/skills/linnex-task-brief/SKILL.md) | Use to plan assigned tasks around scheduled Sync meetings within a given time window. | [Пример](https://linnex.io/documentation/mcp-prompts/#task_brief) |
| [Сверить задачу с решениями в памяти проекта](plugins/portable/skills/linnex-task-context/SKILL.md) | Use to compare an assigned task with decisions recorded in one authorized project memory bank. | [Пример](https://linnex.io/documentation/mcp-prompts/#task_context) |
| [Проверить остаток товара по складам](plugins/portable/skills/linnex-warehouse-lookup/SKILL.md) | Compare on-hand and reserved stock for a known product at permitted warehouses. | [Пример](https://linnex.io/documentation/mcp-prompts/#warehouse_lookup) |
| [Найти первоисточник в Wiki](plugins/portable/skills/linnex-wiki-reference/SKILL.md) | Use to locate and quote a company Wiki page with a reference. | [Пример](https://linnex.io/documentation/mcp-prompts/#wiki_reference) |

### Действия с подтверждением

Для каждого действия выдайте отдельное разрешение при подключении. Проверьте адресата, источник
и текст в Linnex. Навык не может принять решение за пользователя. Результат доступен через `action_status`.

| Навык | When to use | Инструмент после входа |
| --- | --- | --- |
| [Предложить создание ассистента Flows](plugins/portable/skills/linnex-propose-flows-create-assistant/SKILL.md) | Draft a named template assistant with complete role instructions for human approval. | `flows_create_assistant` |
| [Предложить новую инструкцию ассистента Flows](plugins/portable/skills/linnex-propose-flows-revise-assistant/SKILL.md) | Revise the full instructions for a specific template assistant version without changing access. | `flows_revise_assistant` |
| [Проверить ассистента компании на одном примере](plugins/portable/skills/linnex-propose-flows-run-assistant/SKILL.md) | Request one approved trial of a pinned company assistant or an authorized Flows template and verify completion. | `flows_run_assistant` |
| [Перенести проверенную цитату из файла в память](plugins/portable/skills/linnex-propose-networkle-memory-import/SKILL.md) | Propose importing one verified Documents passage with a version and exact offsets into an approved Linnex Memory bank. | `networkle_memory_import` |
| [Предложить запись решения в память проекта](plugins/portable/skills/linnex-propose-networkle-memory-retain/SKILL.md) | Use after an explicit request to remember a decision in one Linnex Memory bank, subject to approval. | `networkle_memory_retain` |
| [Предложить отправку ответа в ветку Sync](plugins/portable/skills/linnex-propose-sync-send-message/SKILL.md) | Prepare one approved plain-text reply to an existing Sync thread, after an explicit request to send. | `sync_send_message` |
| [Предложить новую страницу Wiki для компании](plugins/portable/skills/linnex-propose-wiki-create-page/SKILL.md) | Propose one top-level page of shared guidance only after checking the intended audience. | `wiki_create_page` |
| [Предложить правку страницы Wiki без потери версии](plugins/portable/skills/linnex-propose-wiki-update-markdown/SKILL.md) | Prepare a version-checked Markdown body replacement for one existing Wiki page, preserving unrelated sections. | `wiki_update_markdown` |

[Как выбрать ассистента компании](https://linnex.io/documentation/mcp/) · [Подключения и отзыв доступа](https://linnex.io/frontend/api/mcp-oauth/connections)

[Linnex](https://linnex.io) · [Support](https://linnex.io/support) · [Privacy](https://linnex.io/policy) · [Terms](https://linnex.io/terms)

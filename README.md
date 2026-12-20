# [Linnex](https://linnex.io) · Wiki, Sync & Flows

A teammate asks why the release date moved. Give your agent the Wiki page and the Sync thread. It can check what the team agreed, draft a reply and show you the exact message for approval in Linnex. You choose what the agent can read.

> Read this Wiki page and the Sync thread. Draft a reply with a link to the decision.

## Connect your agent

Install Linnex once, either from your agent’s plugin catalog or from
[Your agents](https://linnex.io/frontend/api/mcp-oauth/connections) in your Linnex workspace.
For a client that accepts a remote MCP address, use `https://linnex.io/flows/api/v1/mcp`.
If your company uses its own address, copy the URL from its connection page.

Sign in, check the company and select the actions you want to allow.
Ask your agent to list its permissions with `linnex_help`.
You can [revoke access](https://linnex.io/frontend/api/mcp-oauth/connections) whenever you like.

## Что можно поручить агенту

Коллега спрашивает в Sync, почему перенесли релиз. Дайте агенту ссылку на страницу Wiki
и ветку обсуждения. Попросите сверить даты и подготовить ответ со ссылкой на решение.
Перед отправкой вы увидите текст и получателя в [Linnex](https://linnex.io).

В разделе [«Свои агенты»](https://linnex.io/frontend/api/mcp-oauth/connections) выберите приложение.
При входе проверьте компанию и укажите, что разрешаете читать.
Для помощника во Flows можно предложить правку инструкции и проверить её на одном вопросе.
Каждое действие, которое меняет данные, вы подтверждаете в Linnex.

## Install · Установка

[Cursor](https://cursor.com/install-mcp?name=linnex&config=eyJ1cmwiOiJodHRwczovL2xpbm5leC5pby9mbG93cy9hcGkvdjEvbWNwIn0%3D) · [Kiro](https://kiro.dev/launch/mcp/add?name=linnex&config=%7B%22url%22%3A%22https%3A%2F%2Flinnex.io%2Fflows%2Fapi%2Fv1%2Fmcp%22%7D) · [VS Code](https://vscode.dev/redirect?url=vscode%3A%2F%2Fchat-plugin%2Finstall%3Fsource%3Dzamb124%252Flinnex-plugins%26plugin%3Dlinnex) · [VS Code Insiders](https://vscode.dev/redirect?url=vscode-insiders%3A%2F%2Fchat-plugin%2Finstall%3Fsource%3Dzamb124%252Flinnex-plugins%26plugin%3Dlinnex)

| Client · Клиент | Terminal · Терминал |
| --- | --- |
| Codex | `codex plugin marketplace add https://github.com/zamb124/linnex-plugins.git && codex plugin add linnex@linnex-plugins` |
| Claude Code | `claude plugin marketplace add zamb124/linnex-plugins && claude plugin install linnex@linnex-plugins` |
| GitHub Copilot CLI | `copilot plugin marketplace add zamb124/linnex-plugins && copilot plugin install linnex@linnex-plugins` |
| Gemini CLI | `gemini extensions install https://github.com/zamb124/linnex-plugins` |

[Linnex](https://linnex.io) · [Support](https://linnex.io/support) · [Privacy](https://linnex.io/policy) · [Terms](https://linnex.io/terms)

# Интерфейсы двух эталонов

Срез исходников QwenShoggoth `a1a7d8187a6733e3fb4ca515d473c7b2f0f23ad6` и Shoggoth-Connector `29c4bcaf9c380572df17c6bec28620d914d31f98`. Ссылки ведут к объявлениям и обработчикам в этих ревизиях. Реестр описывает код оригиналов. Запуск сервисов, доступность функций в конкретной установке и реализация на Rust здесь не оценивались.

## Инструменты QwenShoggoth

В `ToolNames` 58 постоянных имён. Ими пользуются модель, интерфейс и [правила профиля](https://github.com/Krokozor/QwenShoggoth/blob/a1a7d8187a6733e3fb4ca515d473c7b2f0f23ad6/src/Shoggoth.Core/Tools/ToolNames.cs#L3-L9). Состав доступных инструментов зависит от конфигурации и текущего хода.

| Группа и источник | Имена в протоколе |
|---|---|
| [Файлы и поиск](https://github.com/Krokozor/QwenShoggoth/blob/a1a7d8187a6733e3fb4ca515d473c7b2f0f23ad6/src/Shoggoth.Core/Tools/ToolNames.cs#L12-L16) | `read_file`, `write_file`, `edit_file`, `grep`, `search_output` |
| [Git](https://github.com/Krokozor/QwenShoggoth/blob/a1a7d8187a6733e3fb4ca515d473c7b2f0f23ad6/src/Shoggoth.Core/Tools/ToolNames.cs#L19-L23) | `git_status`, `git_diff`, `git_log`, `git_commit`, `merge_branch` |
| [Команды и терминал](https://github.com/Krokozor/QwenShoggoth/blob/a1a7d8187a6733e3fb4ca515d473c7b2f0f23ad6/src/Shoggoth.Core/Tools/ToolNames.cs#L26-L29) | `shell`, `pty_start`, `pty_send`, `pty_read` |
| [Задачи](https://github.com/Krokozor/QwenShoggoth/blob/a1a7d8187a6733e3fb4ca515d473c7b2f0f23ad6/src/Shoggoth.Core/Tools/ToolNames.cs#L32-L36) | `create_task`, `list_tasks`, `move_task`, `task_history`, `assign_task` |
| [Агенты](https://github.com/Krokozor/QwenShoggoth/blob/a1a7d8187a6733e3fb4ca515d473c7b2f0f23ad6/src/Shoggoth.Core/Tools/ToolNames.cs#L37-L41) | `spawn_agent`, `kill_agent`, `send_to_agent`, `list_agents`, `set_slot_priority` |
| [Рабочая папка, наблюдение и поручения](https://github.com/Krokozor/QwenShoggoth/blob/a1a7d8187a6733e3fb4ca515d473c7b2f0f23ad6/src/Shoggoth.Core/Tools/ToolNames.cs#L42-L47) | `set_workdir`, `agent_status`, `read_agent`, `delegate_task`, `pin_file`, `unpin_file` |
| [Ревью, пересборка и план](https://github.com/Krokozor/QwenShoggoth/blob/a1a7d8187a6733e3fb4ca515d473c7b2f0f23ad6/src/Shoggoth.Core/Tools/ToolNames.cs#L49-L56) | `review_task`, `rebuild_harness`, `todo_write` |
| [Изображения и веб](https://github.com/Krokozor/QwenShoggoth/blob/a1a7d8187a6733e3fb4ca515d473c7b2f0f23ad6/src/Shoggoth.Core/Tools/ToolNames.cs#L58-L62) | `load_image`, `webfetch` |
| [MCP и группы инструментов](https://github.com/Krokozor/QwenShoggoth/blob/a1a7d8187a6733e3fb4ca515d473c7b2f0f23ad6/src/Shoggoth.Core/Tools/ToolNames.cs#L64-L70) | `mcp_status`, `mcp_reload`, `activate_shelf`, `deactivate_shelf` |
| [Браузер, страница и ввод](https://github.com/Krokozor/QwenShoggoth/blob/a1a7d8187a6733e3fb4ca515d473c7b2f0f23ad6/src/Shoggoth.Core/Tools/ToolNames.cs#L73-L78) | `browser_navigate`, `browser_screenshot`, `browser_extract`, `browser_click`, `browser_type`, `browser_wait` |
| [Браузер, поиск и сценарии](https://github.com/Krokozor/QwenShoggoth/blob/a1a7d8187a6733e3fb4ca515d473c7b2f0f23ad6/src/Shoggoth.Core/Tools/ToolNames.cs#L81-L85) | `browser_key`, `browser_select`, `browser_scroll`, `browser_find`, `browser_evaluate` |
| [Браузер, обмен данными и диагностика](https://github.com/Krokozor/QwenShoggoth/blob/a1a7d8187a6733e3fb4ca515d473c7b2f0f23ad6/src/Shoggoth.Core/Tools/ToolNames.cs#L86-L91) | `browser_fetch`, `browser_download`, `browser_upload`, `browser_tabs`, `browser_console`, `browser_network` |
| [Завершение хода](https://github.com/Krokozor/QwenShoggoth/blob/a1a7d8187a6733e3fb4ca515d473c7b2f0f23ad6/src/Shoggoth.Core/Tools/ToolNames.cs#L93-L97) | `send_message`, `ask_human` |

[Подключённые серверы](https://github.com/Krokozor/QwenShoggoth/blob/a1a7d8187a6733e3fb4ca515d473c7b2f0f23ad6/src/Shoggoth.Core/Mcp/McpServerManager.cs#L241-L257) добавляют имена по шаблону `{server}_{tool}`. Для вызова хранится исходная пара сервера и операции. Разбирать имя по символу подчёркивания нельзя.

Отдельно [`mcp_tool_search` и `mcp_tool_use`](https://github.com/Krokozor/QwenShoggoth/blob/a1a7d8187a6733e3fb4ca515d473c7b2f0f23ad6/src/Shoggoth.Core/Mcp/McpToolSearch.cs#L15-L41) позволяют найти схему операции и вызвать её. [При подготовке хода](https://github.com/Krokozor/QwenShoggoth/blob/a1a7d8187a6733e3fb4ca515d473c7b2f0f23ad6/src/Shoggoth.Core/Mcp/McpToolSearch.cs#L48-L74) нужен `InMemoryToolRegistry`, положительный `McpSearchThreshold`, свободные и незапрещённые имена обоих инструментов. Разрешённых отложенных операций должно быть не меньше `max(2, McpSearchThreshold)`. В `DirectMcpTools` остаются прямые вызовы. [При исполнении](https://github.com/Krokozor/QwenShoggoth/blob/a1a7d8187a6733e3fb4ca515d473c7b2f0f23ad6/src/Shoggoth.Core/Mcp/McpToolSearch.cs#L76-L88) повторно проверяются регистрация и политика, прямой вызов отложенной операции отклоняется.

В `spawn_agent` только директор может указать [параметр `gateway_model`](https://github.com/Krokozor/QwenShoggoth/blob/a1a7d8187a6733e3fb4ca515d473c7b2f0f23ad6/src/Shoggoth.Core/Runtime/AgentSupervisor.cs#L572-L583). [Список доступных моделей и подсказки владельцев](https://github.com/Krokozor/QwenShoggoth/blob/a1a7d8187a6733e3fb4ca515d473c7b2f0f23ad6/src/Shoggoth.Core/Runtime/GatewayAssignments.cs#L17-L45) не передают адреса и ключи. При недопустимой роли, конфликте профиля или недоступной модели [создание отклоняется](https://github.com/Krokozor/QwenShoggoth/blob/a1a7d8187a6733e3fb4ca515d473c7b2f0f23ad6/tests/Shoggoth.Core.Tests/ManagementToolsTests.cs#L60-L147).

## Страницы QwenShoggoth

У 14 компонентов Blazor объявлено 15 путей. В фигурных скобках указаны параметры страницы.

| Страница и источник | Путь |
|---|---|
| [Рабочая область](https://github.com/Krokozor/QwenShoggoth/blob/a1a7d8187a6733e3fb4ca515d473c7b2f0f23ad6/src/Shoggoth.Host/Components/Pages/Workspace.razor#L1-L2) | `/`, `/workspace` |
| [Сводка](https://github.com/Krokozor/QwenShoggoth/blob/a1a7d8187a6733e3fb4ca515d473c7b2f0f23ad6/src/Shoggoth.Host/Components/Pages/Dashboard.razor#L1) | `/dashboard` |
| [Агенты](https://github.com/Krokozor/QwenShoggoth/blob/a1a7d8187a6733e3fb4ca515d473c7b2f0f23ad6/src/Shoggoth.Host/Components/Pages/Agents.razor#L1) | `/agents` |
| [Чат агента](https://github.com/Krokozor/QwenShoggoth/blob/a1a7d8187a6733e3fb4ca515d473c7b2f0f23ad6/src/Shoggoth.Host/Components/Pages/AgentChat.razor#L1) | `/agents/{AgentId}/chat` |
| [Доска](https://github.com/Krokozor/QwenShoggoth/blob/a1a7d8187a6733e3fb4ca515d473c7b2f0f23ad6/src/Shoggoth.Host/Components/Pages/Kanban.razor#L1) | `/kanban` |
| [Карточка задачи](https://github.com/Krokozor/QwenShoggoth/blob/a1a7d8187a6733e3fb4ca515d473c7b2f0f23ad6/src/Shoggoth.Host/Components/Pages/TaskDetails.razor#L1) | `/tasks/{TaskId}` |
| [Репозитории](https://github.com/Krokozor/QwenShoggoth/blob/a1a7d8187a6733e3fb4ca515d473c7b2f0f23ad6/src/Shoggoth.Host/Components/Pages/ReposState.razor#L1) | `/repos` |
| [Процессы](https://github.com/Krokozor/QwenShoggoth/blob/a1a7d8187a6733e3fb4ca515d473c7b2f0f23ad6/src/Shoggoth.Host/Components/Pages/Processes.razor#L1) | `/processes` |
| [Сборки](https://github.com/Krokozor/QwenShoggoth/blob/a1a7d8187a6733e3fb4ca515d473c7b2f0f23ad6/src/Shoggoth.Host/Components/Pages/Builds.razor#L1) | `/builds` |
| [Инструменты](https://github.com/Krokozor/QwenShoggoth/blob/a1a7d8187a6733e3fb4ca515d473c7b2f0f23ad6/src/Shoggoth.Host/Components/Pages/Tools.razor#L1) | `/tools` |
| [Поиск](https://github.com/Krokozor/QwenShoggoth/blob/a1a7d8187a6733e3fb4ca515d473c7b2f0f23ad6/src/Shoggoth.Host/Components/Pages/Search.razor#L1) | `/search` |
| [Журнал событий](https://github.com/Krokozor/QwenShoggoth/blob/a1a7d8187a6733e3fb4ca515d473c7b2f0f23ad6/src/Shoggoth.Host/Components/Pages/EventsLog.razor#L1) | `/events` |
| [Диагностика](https://github.com/Krokozor/QwenShoggoth/blob/a1a7d8187a6733e3fb4ca515d473c7b2f0f23ad6/src/Shoggoth.Host/Components/Pages/Diagnostics.razor#L1) | `/diagnostics` |
| [Настройки](https://github.com/Krokozor/QwenShoggoth/blob/a1a7d8187a6733e3fb4ca515d473c7b2f0f23ad6/src/Shoggoth.Host/Components/Pages/Settings.razor#L1) | `/settings` |

## HTTP и WebSocket QwenShoggoth

В `Api.cs` зарегистрированы 32 операции HTTP и один маршрут WebSocket. Ещё два GET объявлены в `Program.cs`. [Проверка ключа](https://github.com/Krokozor/QwenShoggoth/blob/a1a7d8187a6733e3fb4ca515d473c7b2f0f23ad6/src/Shoggoth.Host/Program.cs#L682-L712) включается настройкой `Shoggoth:ApiKey` и охватывает `/api`. Хост принимает `X-API-Key` или параметр `api-key`. Страницы, `/health`, `/ui/attention` и WebSocket находятся за пределами этой проверки.

[Активный проект](https://github.com/Krokozor/QwenShoggoth/blob/a1a7d8187a6733e3fb4ca515d473c7b2f0f23ad6/src/Shoggoth.Host/Api.cs#L28-L45) задаёт область доски, фоновых заданий, файлов и сессий агентов. Для выгрузки сохранённого вывода проект указан явно и должен совпасть с активным. Обработчики браузера обращаются к `IBrowserHub` по идентификатору агента.

| Метод и путь | Назначение и источник |
|---|---|
| `GET /api/projects`, `POST /api/projects` | [Список и создание проекта](https://github.com/Krokozor/QwenShoggoth/blob/a1a7d8187a6733e3fb4ca515d473c7b2f0f23ad6/src/Shoggoth.Host/Api.cs#L43-L53) |
| `POST /api/projects/{id}/switch`, `PUT /api/projects/{id}`, `DELETE /api/projects/{id}` | [Выбор, переименование и удаление проекта](https://github.com/Krokozor/QwenShoggoth/blob/a1a7d8187a6733e3fb4ca515d473c7b2f0f23ad6/src/Shoggoth.Host/Api.cs#L54-L77) |
| `GET /api/board`, `POST /api/board` | [Список с фильтром `status` и создание карточки](https://github.com/Krokozor/QwenShoggoth/blob/a1a7d8187a6733e3fb4ca515d473c7b2f0f23ad6/src/Shoggoth.Host/Api.cs#L78-L120) |
| `POST /api/board/{id}/move`, `POST /api/board/{id}/assign` | [Перемещение и назначение исполнителя](https://github.com/Krokozor/QwenShoggoth/blob/a1a7d8187a6733e3fb4ca515d473c7b2f0f23ad6/src/Shoggoth.Host/Api.cs#L121-L190) |
| `POST /api/board/{id}/review`, `POST /api/board/{id}/merge` | [Решение по ревью и слияние](https://github.com/Krokozor/QwenShoggoth/blob/a1a7d8187a6733e3fb4ca515d473c7b2f0f23ad6/src/Shoggoth.Host/Api.cs#L191-L236) |
| `POST /api/board/{id}/beautify` | [Фоновая переработка описания, ответ 202 с `jobId`](https://github.com/Krokozor/QwenShoggoth/blob/a1a7d8187a6733e3fb4ca515d473c7b2f0f23ad6/src/Shoggoth.Host/Api.cs#L237-L271) |
| `GET /api/board/{id}/versions`, `POST /api/board/{id}/versions/{vid}/select`, `POST /api/board/{id}/versions/{vid}/hide` | [Список версий описания, выбор и скрытие](https://github.com/Krokozor/QwenShoggoth/blob/a1a7d8187a6733e3fb4ca515d473c7b2f0f23ad6/src/Shoggoth.Host/Api.cs#L272-L298) |
| `PUT /api/board/{id}/description` | [Ручная правка описания](https://github.com/Krokozor/QwenShoggoth/blob/a1a7d8187a6733e3fb4ca515d473c7b2f0f23ad6/src/Shoggoth.Host/Api.cs#L299-L319) |
| `GET /api/background/jobs`, `GET /api/background/jobs/{id}` | [Список заданий и состояние одного задания](https://github.com/Krokozor/QwenShoggoth/blob/a1a7d8187a6733e3fb4ca515d473c7b2f0f23ad6/src/Shoggoth.Host/Api.cs#L320-L337) |
| `GET /api/agents/{id}/files`, `GET /api/agents/{id}/file` | [Список файлов и чтение по `path`](https://github.com/Krokozor/QwenShoggoth/blob/a1a7d8187a6733e3fb4ca515d473c7b2f0f23ad6/src/Shoggoth.Host/Api.cs#L338-L368) |
| `GET /api/agents/{id}/browser/state`, `GET /api/agents/{id}/browser/thumb` | [Состояние вкладки и превью PNG с кэшем на 5 секунд](https://github.com/Krokozor/QwenShoggoth/blob/a1a7d8187a6733e3fb4ca515d473c7b2f0f23ad6/src/Shoggoth.Host/Api.cs#L374-L430) |
| `POST /api/agents/{id}/browser/navigate` | [Навигация владельца по `url` и `action`](https://github.com/Krokozor/QwenShoggoth/blob/a1a7d8187a6733e3fb4ca515d473c7b2f0f23ad6/src/Shoggoth.Host/Api.cs#L431-L458) |
| `WS /ws/browser/{agentId}` | [Ручное управление открытой вкладкой](https://github.com/Krokozor/QwenShoggoth/blob/a1a7d8187a6733e3fb4ca515d473c7b2f0f23ad6/src/Shoggoth.Host/Api.cs#L460-L497). Второй владелец получает ошибку. [Кадры и ввод останавливаются вместе](https://github.com/Krokozor/QwenShoggoth/blob/a1a7d8187a6733e3fb4ca515d473c7b2f0f23ad6/src/Shoggoth.Host/Api.cs#L500-L544) |
| `GET /api/agents`, `POST /api/agents` | [Список и запуск агента](https://github.com/Krokozor/QwenShoggoth/blob/a1a7d8187a6733e3fb4ca515d473c7b2f0f23ad6/src/Shoggoth.Host/Api.cs#L548-L586) |
| `POST /api/agents/{id}/messages` | [Передача сообщения с возможными вложениями](https://github.com/Krokozor/QwenShoggoth/blob/a1a7d8187a6733e3fb4ca515d473c7b2f0f23ad6/src/Shoggoth.Host/Api.cs#L587-L657) |
| `POST /api/agents/{id}/attachments` | [Загрузка multipart с проверкой типа и размера](https://github.com/Krokozor/QwenShoggoth/blob/a1a7d8187a6733e3fb4ca515d473c7b2f0f23ad6/src/Shoggoth.Host/Api.cs#L659-L706). Ответ содержит `path`, `mime`, `size`, `name` |
| `GET /api/agents/{id}/data` | [Чтение данных агента по `path`](https://github.com/Krokozor/QwenShoggoth/blob/a1a7d8187a6733e3fb4ca515d473c7b2f0f23ad6/src/Shoggoth.Host/Api.cs#L711-L729) |
| `GET /api/projects/{project}/agents/{id}/output/{name}` | [Текст с маскировкой секретов, 404 при несовпадении проекта или отсутствии файла](https://github.com/Krokozor/QwenShoggoth/blob/a1a7d8187a6733e3fb4ca515d473c7b2f0f23ad6/src/Shoggoth.Host/Api.cs#L730-L738) |
| `POST /api/agents/{id}/kill` | [Остановка агента](https://github.com/Krokozor/QwenShoggoth/blob/a1a7d8187a6733e3fb4ca515d473c7b2f0f23ad6/src/Shoggoth.Host/Api.cs#L740-L761) |
| `GET /api/agents/{id}/todo`, `POST /api/agents/{id}/todo` | [Чтение и запись плана](https://github.com/Krokozor/QwenShoggoth/blob/a1a7d8187a6733e3fb4ca515d473c7b2f0f23ad6/src/Shoggoth.Host/Api.cs#L762-L818) |
| `GET /health` | [Состояние хоста, каталог данных, восстановленные сессии, счётчики и активный проект](https://github.com/Krokozor/QwenShoggoth/blob/a1a7d8187a6733e3fb4ca515d473c7b2f0f23ad6/src/Shoggoth.Host/Program.cs#L897-L905) |
| `GET /ui/attention` | [Сигналы `question`, `failure`, `final` с временем и фрагментом текста](https://github.com/Krokozor/QwenShoggoth/blob/a1a7d8187a6733e3fb4ca515d473c7b2f0f23ad6/src/Shoggoth.Host/Program.cs#L907-L935). Без проекта массив пуст |

## Шлюз Shoggoth-Connector

Всего 43 сочетания метода и пути. Включены 8 путей страниц, перенаправлений и ресурсов. Варианты с префиксом модели отдельно не считаются. Адреса отсчитываются от корня шлюза. [Шлюз разбирает Bearer](https://github.com/tnag700/Shoggoth-Connector/blob/29c4bcaf9c380572df17c6bec28620d914d31f98/src/gateway/server.mjs#L278-L289) и проверяет полномочия для каждой группы.

### Публичные ресурсы

| Метод и путь | Результат и источник |
|---|---|
| `GET /health` | [Ответ со статусом `ok`](https://github.com/tnag700/Shoggoth-Connector/blob/29c4bcaf9c380572df17c6bec28620d914d31f98/src/gateway/server.mjs#L282-L285) |
| `GET /account`, `GET /admin` | [Перенаправление 302 на путь с завершающей косой чертой](https://github.com/tnag700/Shoggoth-Connector/blob/29c4bcaf9c380572df17c6bec28620d914d31f98/src/gateway/dashboard.mjs#L15-L20) |
| `GET /account/`, `GET /account/account.css`, `GET /account/account.mjs` | [Страница кабинета, стили и сценарий](https://github.com/tnag700/Shoggoth-Connector/blob/29c4bcaf9c380572df17c6bec28620d914d31f98/src/gateway/dashboard.mjs#L6-L9) |
| `GET /admin/`, `GET /admin/panel.css`, `GET /admin/panel.mjs` | [Страница администратора, стили и сценарий](https://github.com/tnag700/Shoggoth-Connector/blob/29c4bcaf9c380572df17c6bec28620d914d31f98/src/gateway/dashboard.mjs#L10-L13) |

### Кабинет участника и регистрация устройства

| Метод и путь | Условия и результат |
|---|---|
| `POST /account/register`, `POST /account/login` | [Регистрация по приглашению или вход, возврат сессии с кодом 201 или 200](https://github.com/tnag700/Shoggoth-Connector/blob/29c4bcaf9c380572df17c6bec28620d914d31f98/src/gateway/server.mjs#L320-L328) |
| `POST /account/presence`, `POST /account/overview` | [Сессия участника, отметка версии клиента и обзор шлюза](https://github.com/tnag700/Shoggoth-Connector/blob/29c4bcaf9c380572df17c6bec28620d914d31f98/src/gateway/server.mjs#L328-L340). Флаг `openCodeOwners` добавляет маршруты владельцев |
| `POST /account/logout`, `POST /account/end-session` | [Выход из текущей сессии](https://github.com/tnag700/Shoggoth-Connector/blob/29c4bcaf9c380572df17c6bec28620d914d31f98/src/gateway/server.mjs#L341-L344) или [завершение по `id`](https://github.com/tnag700/Shoggoth-Connector/blob/29c4bcaf9c380572df17c6bec28620d914d31f98/src/gateway/server.mjs#L361-L364) |
| `POST /account/harness-key`, `POST /account/revoke-harness-key` | [Получение и отзыв ключа для запросов моделей](https://github.com/tnag700/Shoggoth-Connector/blob/29c4bcaf9c380572df17c6bec28620d914d31f98/src/gateway/server.mjs#L345-L354) |
| `POST /account/connect`, `POST /account/pair` | [Привязка устройства через сессию](https://github.com/tnag700/Shoggoth-Connector/blob/29c4bcaf9c380572df17c6bec28620d914d31f98/src/gateway/server.mjs#L355-L360) или [выдача кода сопряжения](https://github.com/tnag700/Shoggoth-Connector/blob/29c4bcaf9c380572df17c6bec28620d914d31f98/src/gateway/server.mjs#L365) |
| `POST /enroll` | [Регистрация устройства с кодом в Bearer](https://github.com/tnag700/Shoggoth-Connector/blob/29c4bcaf9c380572df17c6bec28620d914d31f98/src/gateway/server.mjs#L378-L383). [Код действует 10 минут, заменяется при перевыпуске и удаляется после привязки](https://github.com/tnag700/Shoggoth-Connector/blob/29c4bcaf9c380572df17c6bec28620d914d31f98/src/gateway/accounts.mjs#L209-L224) |
| `POST /account/devices`, `POST /account/revoke` | [Свои устройства, сессии клиента и признак наличия ключа. Отзыв ограничен устройствами участника](https://github.com/tnag700/Shoggoth-Connector/blob/29c4bcaf9c380572df17c6bec28620d914d31f98/src/gateway/server.mjs#L366-L376) |

**Расхождение версий.** Клиент Windows [формирует адрес кабинета](https://github.com/tnag700/Shoggoth-Connector/blob/29c4bcaf9c380572df17c6bec28620d914d31f98/src/Desktop/Account.cs#L35-L48) и [запрашивает](https://github.com/tnag700/Shoggoth-Connector/blob/29c4bcaf9c380572df17c6bec28620d914d31f98/src/Desktop/Account.cs#L144) `POST /account/efficiency`. Для действующей сессии цепочка [обработчиков шлюза](https://github.com/tnag700/Shoggoth-Connector/blob/29c4bcaf9c380572df17c6bec28620d914d31f98/src/gateway/server.mjs#L320-L376) заканчивается ответом 404 `unknown_account_route`. [Клиент показывает предупреждение](https://github.com/tnag700/Shoggoth-Connector/blob/29c4bcaf9c380572df17c6bec28620d914d31f98/src/Desktop/Account.cs#L72-L76). Упоминание версии 1.9 в сообщении само по себе не подтверждает поддержку рейтинга. Запрос исключён из числа маршрутов шлюза.

### Администрирование

| Метод и путь | Условия и результат |
|---|---|
| `POST /admin/login`, `POST /admin/logout` | [Вход по полномочиям администратора и завершение его сессии](https://github.com/tnag700/Shoggoth-Connector/blob/29c4bcaf9c380572df17c6bec28620d914d31f98/src/gateway/server.mjs#L290-L300) |
| `GET /admin/state`, `GET /admin/diagnostics/{id}` | [Состояние и события либо отчёт по 12 строчным шестнадцатеричным знакам](https://github.com/tnag700/Shoggoth-Connector/blob/29c4bcaf9c380572df17c6bec28620d914d31f98/src/gateway/server.mjs#L301-L308). При отсутствии отчёта 404 |
| `POST /admin/change` | [Повторная проверка сессии после чтения тела и запись в журнал](https://github.com/tnag700/Shoggoth-Connector/blob/29c4bcaf9c380572df17c6bec28620d914d31f98/src/gateway/server.mjs#L309-L318). [Действия](https://github.com/tnag700/Shoggoth-Connector/blob/29c4bcaf9c380572df17c6bec28620d914d31f98/src/gateway/dashboard.mjs#L105-L145) включают `invite`, `suspend`, `delete_member`, `revoke` и `settings` |

### Клиенты моделей

[Ключ участника для харнеса или ключ `consumer`](https://github.com/tnag700/Shoggoth-Connector/blob/29c4bcaf9c380572df17c6bec28620d914d31f98/src/gateway/server.mjs#L434-L445) даёт доступ к запросам моделей. [QwenShoggoth получает ёмкость и сведения о серверах](https://github.com/Krokozor/QwenShoggoth/blob/a1a7d8187a6733e3fb4ca515d473c7b2f0f23ad6/src/Shoggoth.Host/GatewayDiscovery.cs#L168-L198) и [формирует адрес](https://github.com/Krokozor/QwenShoggoth/blob/a1a7d8187a6733e3fb4ca515d473c7b2f0f23ad6/src/Shoggoth.Host/GatewayDiscovery.cs#L260-L279) с префиксом `/p/{base64url}`, где закодировано имя модели в UTF-8 без заполнения. Префикс применим ко всем строкам ниже, кроме `/v1/servers`.

| Метод и путь | Условия и результат |
|---|---|
| `GET /v1/servers` | [Только общий маршрут. Серверы, владельцы, производительность и возможности моделей](https://github.com/tnag700/Shoggoth-Connector/blob/29c4bcaf9c380572df17c6bec28620d914d31f98/src/gateway/server.mjs#L448-L462) |
| `GET /v1/capacity`, `GET /v1/models` | [Модели и слоты либо список моделей](https://github.com/tnag700/Shoggoth-Connector/blob/29c4bcaf9c380572df17c6bec28620d914d31f98/src/gateway/server.mjs#L463-L465). Только у `/v1/models` фильтр `available=true` оставляет модели со свободными слотами |
| `GET /props`, `GET /v1/props` | [Свойства одной модели, иначе 409](https://github.com/tnag700/Shoggoth-Connector/blob/29c4bcaf9c380572df17c6bec28620d914d31f98/src/gateway/server.mjs#L466-L475). `total_slots` учитывает допуск в очередь, `physical_slots` отражает физическую ёмкость |
| `POST /v1/chat/completions` | [Запрос генерации](https://github.com/tnag700/Shoggoth-Connector/blob/29c4bcaf9c380572df17c6bec28620d914d31f98/src/gateway/server.mjs#L477-L499). Несовпадение `model` с префиксом даёт 503 `model_offline`. Без префикса возможен выбор владельца через `model~owner~tag`. [Перед выдачей шлюз сверяет владельца](https://github.com/tnag700/Shoggoth-Connector/blob/29c4bcaf9c380572df17c6bec28620d914d31f98/src/gateway/server.mjs#L125-L131) |
| `GET /v1/queue` | [Позиция в очереди](https://github.com/tnag700/Shoggoth-Connector/blob/29c4bcaf9c380572df17c6bec28620d914d31f98/src/gateway/server.mjs#L439-L447) по `X-Shoggoth-Queue-Id` из 32 строчных шестнадцатеричных знаков. Билет привязан к ключу и выбранному маршруту. [При наблюдении QwenShoggoth создаёт новый билет на каждую попытку](https://github.com/Krokozor/QwenShoggoth/blob/a1a7d8187a6733e3fb4ca515d473c7b2f0f23ad6/src/Shoggoth.Infrastructure/Llm/GatewayQueue.cs#L9-L31) |

### Исполнитель

Для всей группы [нужен ключ устройства](https://github.com/tnag700/Shoggoth-Connector/blob/29c4bcaf9c380572df17c6bec28620d914d31f98/src/gateway/server.mjs#L384-L391). Исполнитель связывает шлюз с [локальными протоколами OpenAI, Ollama и Anthropic](https://github.com/tnag700/Shoggoth-Connector/blob/29c4bcaf9c380572df17c6bec28620d914d31f98/src/worker/providers.mjs#L185-L198).

| Метод и путь | Условия и результат |
|---|---|
| `POST /worker/overview` | [Обзор только для доверенного устройства, иначе 403](https://github.com/tnag700/Shoggoth-Connector/blob/29c4bcaf9c380572df17c6bec28620d914d31f98/src/gateway/server.mjs#L387-L392) |
| `POST /worker/control`, `POST /worker/poll` | [Обмен настройками и опрос заданий](https://github.com/tnag700/Shoggoth-Connector/blob/29c4bcaf9c380572df17c6bec28620d914d31f98/src/gateway/server.mjs#L393-L398). [Порядок опросов, повтор и отмена](https://github.com/tnag700/Shoggoth-Connector/blob/29c4bcaf9c380572df17c6bec28620d914d31f98/src/gateway/server.mjs#L172-L196) зависят от экземпляра и номера запроса |
| `POST /worker/job` | [Получение тела предложения по `X-Job-Id`](https://github.com/tnag700/Shoggoth-Connector/blob/29c4bcaf9c380572df17c6bec28620d914d31f98/src/gateway/server.mjs#L399-L411). Просроченный, уже выданный или чужой идентификатор даёт 409 `expired_job` |
| `POST /worker/result` | [Приём результата](https://github.com/tnag700/Shoggoth-Connector/blob/29c4bcaf9c380572df17c6bec28620d914d31f98/src/gateway/server.mjs#L412) по [`X-Job-Id` и `X-Engine-Status`](https://github.com/tnag700/Shoggoth-Connector/blob/29c4bcaf9c380572df17c6bec28620d914d31f98/src/gateway/server.mjs#L240-L270). Шлюз передаёт JSON или SSE, ограничивает ответ 32 МиБ и отклоняет повторную загрузку |
| `POST /worker/diagnostics` | [Приём версии и записей диагностики, тело до 12 КиБ](https://github.com/tnag700/Shoggoth-Connector/blob/29c4bcaf9c380572df17c6bec28620d914d31f98/src/gateway/server.mjs#L413-L417) |
| `POST /worker/leave` | [Уход с указанием экземпляра и причины](https://github.com/tnag700/Shoggoth-Connector/blob/29c4bcaf9c380572df17c6bec28620d914d31f98/src/gateway/server.mjs#L418-L432). Запоздалое уведомление не закрывает новый экземпляр |

**Совместимость исполнителей.** При `jobDownload=1` [шлюз сначала выдаёт предложение](https://github.com/tnag700/Shoggoth-Connector/blob/29c4bcaf9c380572df17c6bec28620d914d31f98/src/gateway/server.mjs#L134-L154), а [исполнитель сверяет идентификатор и модель после загрузки](https://github.com/tnag700/Shoggoth-Connector/blob/29c4bcaf9c380572df17c6bec28620d914d31f98/src/worker/connector.mjs#L118-L150). Без этого признака тело передаётся сразу в ответе на опрос. При утрате `chatParts=1` [расширенный запрос до отправки отклоняется](https://github.com/tnag700/Shoggoth-Connector/blob/29c4bcaf9c380572df17c6bec28620d914d31f98/src/gateway/server.mjs#L184-L193) с 503 `connector_update_required`.

### Обновления Windows x64

[Шлюз принимает ключ устройства или сессию участника](https://github.com/tnag700/Shoggoth-Connector/blob/29c4bcaf9c380572df17c6bec28620d914d31f98/src/gateway/server.mjs#L286-L289).

| Метод и путь | Условия и результат |
|---|---|
| `GET /releases/windows-x64` | [Подписанный манифест](https://github.com/tnag700/Shoggoth-Connector/blob/29c4bcaf9c380572df17c6bec28620d914d31f98/src/gateway/downloads.mjs#L18-L31) с полями `version`, `size`, `sha256`, `signature`. При недоступном или недействительном релизе 503 |
| `GET /releases/windows-x64/zip` | [Архив целиком либо один диапазон байтов](https://github.com/tnag700/Shoggoth-Connector/blob/29c4bcaf9c380572df17c6bec28620d914d31f98/src/gateway/downloads.mjs#L32-L49). Ответы 200, 206 и 416 соответственно для полной загрузки, корректного и неверного диапазона |

Клиент [проверяет подпись, размер и SHA-256](https://github.com/tnag700/Shoggoth-Connector/blob/29c4bcaf9c380572df17c6bec28620d914d31f98/src/Desktop/Updates.cs#L66-L96), [собирает обновление из предыдущего ZIP и диапазонов](https://github.com/tnag700/Shoggoth-Connector/blob/29c4bcaf9c380572df17c6bec28620d914d31f98/src/Desktop/Updates.cs#L130-L146). При обрабатываемом сбое частичной загрузки [автоматически запрашивает полный архив](https://github.com/tnag700/Shoggoth-Connector/blob/29c4bcaf9c380572df17c6bec28620d914d31f98/src/Desktop/Updates.cs#L148-L174), если пользователь не отменил операцию. [Подготовка и запуск](https://github.com/tnag700/Shoggoth-Connector/blob/29c4bcaf9c380572df17c6bec28620d914d31f98/src/Desktop/Updates.cs#L176-L219) требуют более новой версии и повторной проверки архива. Это поведение исходного клиента важно учитывать при проектировании механизма обновлений RustShaggot.

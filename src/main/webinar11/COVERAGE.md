# Покрытие вебинара 11

Сверка презентации вебинара 11 «Multi-agent workflow: выбор, запуск и контроль параллельной работы» с пятью лекциями уровня 15, практикой research-workflow и контрольными вопросами. Материалы покрывают содержательные блоки презентации и дополняют их инженерными деталями.

**Презентация:** https://ru-claude-code-11-772d.javarush-university.workers.dev/#slide-1

## Матрица покрытия

| Блок презентации | Где покрыто | Статус |
|---|---|---|
| Один Claude как решение по умолчанию | Лекции 1, 2 | Покрыто |
| Четыре модели координации: subagents, agent view, agent teams, dynamic workflows | Лекция 1 | Покрыто и уточнено |
| `/subtask` и `/fork`: разные входы fork/join | Лекции 1, 4 | Покрыто |
| Сначала разведка, потом split | Лекции 1, 2, 5 | Покрыто |
| Contract freeze до параллельных edits | Лекции 2, 5 | Покрыто |
| Fork/join вживую: overlapping time и точка сборки | Лекция 4 | Покрыто |
| Join как сборка общего результата, а не сообщений | Лекция 4 | Покрыто |
| Schema, stable ID, provenance, `CONFLICT`, partial coverage | Лекции 4, 5; практика | Покрыто |
| Agent view и «зомби-сессии» | Лекция 1 | Покрыто |
| `claude --bg --name`, `claude agents`, `Space`, `Enter`, `/list-agents` | Лекция 1 | Покрыто |
| Agent team: peers, mailbox, shared task list | Лекция 3 | Покрыто |
| Практические ограничения agent team | Лекция 3 | Покрыто |
| Роль не равна агенту | Лекция 4 | Покрыто |
| Planner / executor / verifier | Лекция 4 | Покрыто |
| Researcher / implementer / reviewer | Лекция 4 | Покрыто |
| Architect / coder / tester | Лекция 4 | Покрыто |
| Три пользовательских выхода: `VERIFIED`, `REWORK`, `BLOCKED` | Лекция 4 | Покрыто |
| `/goal` не запускает tests; нужен deterministic stop | Лекция 4 | Покрыто |
| Один write-owner на границу | Лекция 5 | Покрыто |
| Delegation brief: scope, boundaries, done/evidence, return/escalation | Лекция 5 | Покрыто |
| Настоящий parallel pipeline: merge owner и integration verifier | Лекция 5 | Покрыто |
| Один worker упал: timeout, retry, replacement, partial join | Лекция 5 | Покрыто |
| Встроенный лимит subagents | Лекция 5 | Покрыто и уточнено |
| Практика: single-agent baseline и parallel run | `webinar11/practice/` | Покрыто |
| Практика: два источника, два collector, provenance | `webinar11/practice/` | Покрыто |
| Практика: digest, conflicts, partial coverage, verifier | `webinar11/practice/` | Покрыто |
| Практика: verdict по полноте, ошибкам, времени, token cost, review | `webinar11/practice/` | Покрыто |
| Практика: fallback без Firecrawl/одновременного запуска | `webinar11/practice/` | Покрыто |
| Контрольные вопросы по уровню 15 | `level15/CONTROL_QUESTIONS.html` | Покрыто |

## Расширения сверх презентации

- Лекция 1 подробнее разводит уровни координации и модификаторы: plan mode, worktree, background session.
- Лекция 2 добавляет fitness check, антикритерии shared state и safety net, примеры COM-512/COM-518.
- Лекция 3 добавляет компоненты agent team, human checkpoint, опасные обещания и схему Workflow Kit.
- Лекция 4 добавляет четыре паттерна, termination model и pipeline diagram как артефакт.
- Лекция 5 добавляет оси деления, delegation brief, stop condition, handoff и failure path.
- Практика добавляет baseline, provenance, partial coverage, verifier и честную симуляцию.
- Контрольные вопросы связывают пять лекций, презентацию и практику.

## Проверка полноты конспектов

- 5 лекций уровня 15 имеют `summary.txt` и `index.html`.
- В каждой лекции ровно одна практика на 15–25 минут.
- 30 контрольных вопросов: 25 базовых и 5 прикладных.
- Практика вебинара вынесена отдельно: `webinar11/practice/`.
- Навигация связывает лекции, практику и контрольные вопросы.
- HTML валиден, относительные ссылки проверены.
- В материалах нет реальных ключей, секретов и персональных данных.
- При синхронизации ничего не удалялось: добавлены четыре модели координации, agent view, fork/join, ограничения agent team и failure path.

## Остаточные ограничения

- Имена команд, флагов и поверхностей (`/subtask`, `/fork`, `claude agents`, `/workflows`, `ultracode`) зависят от версии Claude Code.
- Agent team экспериментальны и требуют `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`; shared task list зависит от Task tools.
- Автоматической worktree-изоляции между teammates нет — файлы нужно разделять до старта.
- `/resume` не восстанавливает in-process teammates.
- Встроенный лимит subagents — защита от лавины, а не полноценный failure path.
- Презентация остаётся источником верхнего уровня; при её обновлении матрицу нужно пересобрать.

## Итог

Уровень 15 покрывает презентацию вебинара 11: default one Claude, четыре модели координации, discovery и contract freeze, fork/join, agent view, agent teams, orchestration patterns, delegation brief, parallel pipeline и failure path. Все пять лекций, 30 вопросов и практика research-workflow собраны.

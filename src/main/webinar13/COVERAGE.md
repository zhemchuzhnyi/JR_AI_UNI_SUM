# Покрытие вебинара 13

Сверка презентации вебинара 13 «Issue-to-PR: от тикета к одобренному плану» с пятью лекциями уровня 17, практикой issue-to-PR и контрольными вопросами. Материалы покрывают содержательные блоки презентации и дополняют их инженерными деталями.

**Презентация:** https://ru-claude-code-13-64c3.javarush-university.workers.dev/#slide-1

## Матрица покрытия

| Блок презентации | Где покрыто | Статус |
|---|---|---|
| Маршрут issue-to-PR: gh issue view → breakdown → answers → SPEC → plan → approval → slices | Лекции 1, 4, 5; практика | Покрыто |
| Обманчиво ясный тикет #731 и предложенный fix | Лекции 1, 2 | Покрыто |
| Claude разбирает тикет на fact / expected / hypothesis / unknown | Лекция 2; практика | Покрыто |
| Три масштаба: tiny, multi-file, high-risk | Лекция 1; практика | Покрыто |
| Интервью до SPEC: Goal, Acceptance criteria, Risks, Non-goals | Лекция 2; практика | Покрыто |
| «Не знаю» как ответ и open question в Risks | Лекция 2; практика | Покрыто |
| Неизвестность получает owner | Лекция 2; практика | Покрыто |
| Исследование без правок в plan mode | Лекция 3; практика | Покрыто |
| Не картографировать весь repo; идти по path данных | Лекция 3; практика | Покрыто |
| Evidence меняет решение | Лекция 3 | Покрыто |
| Investigation Note и evidence vs hypothesis | Лекция 3; практика | Покрыто |
| План в файле, `plansDirectory`, `Based on` | Лекция 4; практика | Покрыто |
| Риски, checks и stop conditions | Лекция 4; практика | Покрыто |
| Revise плана | Лекция 4; практика | Покрыто |
| Slices с checks | Лекция 5; практика | Покрыто |
| Передача в реализацию в чистом контексте | Лекция 4; практика | Покрыто |
| Чек-лист готовности плана | Лекция 4; практика | Покрыто |
| Практика: breakdown → SPEC → plan → slices | `webinar13/practice/` | Покрыто |
| Практика: масштаб и revise | `webinar13/practice/` | Покрыто |
| Практика: no code, fallback | `webinar13/practice/` | Покрыто |
| Контрольные вопросы по уровню 17 | `level17/CONTROL_QUESTIONS.html` | Покрыто |

## Что добавлено при синхронизации

Ничего не удалялось; добавлены отсутствующие блоки презентации:

- **Лекция 1** — три масштаба: tiny, multi-file, high-risk.
- **Лекция 2** — интервью до SPEC, «не знаю» в Risks, owner для unknowns и блокирующие unknowns.
- **Лекция 4** — `plansDirectory`, план в файле, `Based on`, approval menu, revise, clean-context handoff и readiness checklist.
- **Практика** — определение масштаба и журнал revise.

## Проверка практики

Практика `webinar13/practice/` проверена по блокам презентации:

| Требование презентации | Где в практике | Статус |
|---|---|---|
| gh issue view или вставка тикета | Шаг 1, fallback | Покрыто |
| Разбор fact / expected / hypothesis / unknown | Шаг 1 | Покрыто |
| Три масштаба | Шаг 1 | Покрыто |
| Интервью и SPEC | Шаг 2 | Покрыто |
| Proposed fix не в Acceptance criteria | Шаг 2, проверка | Покрыто |
| Owner unknowns | Шаг 3 | Покрыто |
| Plan mode без правок | Шаг 4 | Покрыто |
| Path данных UI → API → service → repository | Шаг 4 | Покрыто |
| Tests и consumers | Шаг 4 | Покрыто |
| План в файле | Шаг 5 | Покрыто |
| Risks + checks + stop | Шаг 6 | Покрыто |
| Revise | Шаг 7 + plan-review | Покрыто |
| Slices с checks | Шаг 7 | Покрыто |
| Clean-context handoff | Шаг 8 | Покрыто |
| Readiness checklist | Отдельная секция | Покрыто |
| Fallback без gh / plan mode / Claude Code | Последняя секция | Покрыто |

## Проверка наполненности

| Лекция | Содержательных разделов | Практика | Ключевые артефакты |
|---|---:|---|---|
| 1. Issue-to-PR workflow | 8 | есть | маршрут, роли, три масштаба |
| 2. Issue Intake Note | 7 | есть | `issue-intake-note.md`, SPEC |
| 3. Plan-mode investigation | 9 | есть | `investigation-note.md` |
| 4. Implementation Plan | 9 | есть | `implementation-plan.md`, `plan-review.md` |
| 5. PR slices | 7 | есть | раздел `PR slices` |

- В каждой лекции ровно одна практика на 15–25 минут.
- 30 контрольных вопросов: 25 базовых и 5 прикладных.
- Отдельная практика вебинара: `webinar13/practice/`.
- HTML валиден, относительные ссылки проверены.
- Нет реальных секретов и production-данных.

## Остаточные ограничения

- `gh`, `/plan`, `plansDirectory`, `showClearContextOnPlanAccept`, `/ultraplan` зависят от версии Claude Code.
- План из облачного планировщика нужно валидировать человеку; политика разрешений зависит от команды.
- В практике используется учебный issue #731; реальные тикеты и данные не нужны.
- Презентация остаётся источником верхнего уровня; при её обновлении матрицу нужно пересобрать.

## Итог

Уровень 17 покрывает презентацию вебинара 13: route issue-to-PR, breakdown, три масштаба, интервью и SPEC, owner unknowns, plan-mode investigation, approved plan, risks/checks/stops, revise, slices, clean-context handoff и readiness checklist. Все пять лекций, 30 вопросов и практика issue-to-PR собраны.

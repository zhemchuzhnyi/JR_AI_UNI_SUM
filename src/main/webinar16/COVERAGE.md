# Покрытие вебинара 16

Сверка презентации вебинара 16 «Static checks и безопасный refactoring» с пятью лекциями уровня 20 и практикой DeliveryQuoteService. Материалы покрывают содержательные блоки презентации и дополняют их инженерными деталями.

**Презентация:** https://ru-claude-code-16-89f5.javarush-university.workers.dev/

## Матрица покрытия

| Блок презентации | Где покрыто | Статус |
|---|---|---|
| Tests green. Refactor unsafe: `12 passed` и `TS2339` | Лекция 1; практика | Покрыто |
| Почему один зелёный sensor не доказывает безопасность изменения | Лекция 1 | Покрыто |
| Harness — не одна зелёная лампа: claim limits каждого sensor | Лекция 1 | Покрыто |
| Baseline до первой правки, pre-existing failures и after delta | Лекция 1; практика | Покрыто |
| Нет baseline → `INCONCLUSIVE`, а не `safe` | Лекция 1; практика | Покрыто |
| Claude сначала находит существующий contract проекта, а не новый toolchain | Лекция 1; практика | Покрыто |
| `CLAUDE.md` и проектный skill `.claude/skills/verify/SKILL.md` | Лекция 1; практика | Покрыто |
| Impact map до Edit: symbol, callers, type consumers, tests, allowed files, uncertainty | Лекция 1; практика | Покрыто |
| Code intelligence, `typescript-lsp` и dynamic uncertainty | Лекция 1 | Покрыто |
| Refactoring держится на одном обещании: structural change without behavior change | Лекция 2 | Покрыто |
| Граница refactor vs bugfix, feature, migration, rewrite | Лекция 2 | Покрыто |
| Контракт шире return value: public type, side effects, carrier call, log timing | Лекция 2 | Покрыто |
| Деталь становится observable, когда у неё есть consumer | Лекция 2 | Покрыто |
| Два characterization-сценария до production Edit | Лекция 3; практика | Покрыто |
| Characterization не доказывает правильность поведения | Лекция 3 | Покрыто |
| Golden master сохраняет и странности; подозрительное значение — uncertainty | Лекция 3; практика | Покрыто |
| Safe loop: structural goal → baseline/safety net → step → sensors → diff → commit | Лекция 4; практика | Покрыто |
| Hooks `PostToolUse` на Edit/Write и `Stop` для typecheck | Лекция 4 | Покрыто |
| Временный обратимый checkpoint; broader relevant checks после последнего шага | Лекция 4 | Покрыто |
| Prompt задаёт scope, non-goals, stop condition и требует commands/outputs/diff | Лекция 4; практика | Покрыто |
| Green checks не принимают diff: A commit, B reject, C INCONCLUSIVE | Лекция 4; практика | Покрыто |
| Архитектурный refactor меняет направление знания | Лекция 5 | Покрыто |
| Adapter и interface только там, где seam становится яснее | Лекция 5; практика | Покрыто |
| Acceptance проверяет и безопасность, и structural payoff | Лекция 5; практика | Покрыто |
| Claim limits для acceptance evidence | Лекция 5 | Покрыто |
| Prompt возвращает evidence, а не победный текст | Лекция 4 | Покрыто |
| Verdicts `BEHAVIOR_PRESERVED`, `BEHAVIOR_CHANGED`, `INCONCLUSIVE` | Лекции 4, 5; практика | Покрыто |
| Финал: evidence вместо слова `safe` | Лекция 5; практика | Покрыто |
| Практика DeliveryQuoteService | `webinar16/practice/` | Покрыто |
| Контрольные вопросы по уровню 20 | `level20/CONTROL_QUESTIONS.html` | Покрыто |

## Что добавлено при синхронизации

Ничего не удалялось; добавлены отсутствующие блоки презентации:

- **Лекция 1** — baseline до Edit, таблица claim limits sensors, `inspect` при `12 passed` + `TS2339`, проектный skill verify, impact map uncertainty и code intelligence plugins.
- **Лекция 2** — контракт шире return value: public type, side effects, carrier call, log timing и consumer как критерий observable.
- **Лекция 3** — golden master и обработка подозрительных значений через uncertainty, а не bugfix внутри refactor.
- **Лекция 4** — hooks `PostToolUse`/`Stop`, временный checkpoint и broader checks, evidence из commands/outputs/diff, три green-кейса A/B/C.
- **Лекция 5** — финальная карточка evidence с `NOT PROVEN`, claim limits критериев приёмки, adapter evidence, verdicts и `INCONCLUSIVE`.
- **Практика** — capstone DeliveryQuoteService с harness map, baseline, impact map, observable contract, characterization, safe step и final evidence.
- **Контрольные вопросы** — 30 открытых вопросов: 25 базовых по лекциям и 5 прикладных сценариев.

## Проверка практики

Практика `webinar16/practice/` проверена по блокам презентации:

| Требование презентации | Где в практике | Статус |
|---|---|---|
| Tests green, typecheck red → inspect | Исходная ситуация | Покрыто |
| Harness map: fast/targeted/broad, claim limits, missing checks | Шаг 1 | Покрыто |
| Baseline до Edit и before/after delta | Шаг 1 | Покрыто |
| Impact map до Edit с uncertainty | Шаг 2 | Покрыто |
| Observable contract шире return value | Шаг 3 | Покрыто |
| Два characterization-теста и golden-master странности | Шаг 4 | Покрыто |
| Prompt с scope, guardrails и stop condition | Шаг 5 | Покрыто |
| Diff review, A/B/C verdicts и `REFACTOR_EVIDENCE.md` | Шаг 6 | Покрыто |
| Архитектурный adapter как новый шаг | Отдельная секция | Покрыто |
| Fallback без Claude Code/TS/git/CI | Последняя секция | Покрыто |

## Проверка наполненности

| Лекция | Содержательных разделов | Практика | Ключевые артефакты |
|---|---:|---|---|
| 1. Verification harness: сенсоры | 8 | есть | harness map, baseline |
| 2. Refactoring и behavior preservation | 7 | есть | observable contract, TASK_SPEC |
| 3. Lightweight characterization | 8 | есть | characterization tests, golden master notes |
| 4. Safe incremental refactoring loop | 9 | есть | REFACTOR_STEP.md, commit |
| 5. Архитектурный refactoring и приёмка PR | 7 | есть | PR description, REVIEW_NOTES.md |

- В каждой лекции ровно одна практика на 15–25 минут.
- Отдельная практика вебинара: `webinar16/practice/`.
- 30 контрольных вопросов: 25 базовых и 5 прикладных.
- HTML валиден, относительные ссылки проверены.
- Нет реальных секретов и production-данных.

## Остаточные ограничения

- `PostToolUse`/`Stop` hooks, `deny`-правила, code intelligence plugins, проектный skill и `/verify` зависят от версии Claude Code и окружения.
- `typescript-lsp` требует отдельной установки language server.
- В практике TypeScript/test runner/CI могут быть заменены учебным аналогом или симуляцией с явной пометкой.
- Динамические consumers (reflection, plugins, runtime registration) могут остаться вне статического impact map и должны быть отмечены как uncertainty.
- Презентация остаётся источником верхнего уровня; при её обновлении матрицу нужно пересобрать.

## Итог

Уровень 20 покрывает презентацию вебинара 16: static checks и claim limits sensors, baseline, поиск существующего harness, impact map, observable contract, characterization и golden master, safe incremental loop с hooks и stop conditions, green-check verdicts, архитектурный refactor с направлением зависимостей, критерии приёмки PR и финальное evidence вместо слова `safe`. Все пять лекций, практика DeliveryQuoteService и 30 контрольных вопросов собраны.

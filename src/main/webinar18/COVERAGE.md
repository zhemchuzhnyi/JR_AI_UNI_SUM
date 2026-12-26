# Покрытие вебинара 18

Сверка презентации вебинара 18 **«Release с Claude Code: quality gates, документация и internal tools»** с пятью лекциями уровня 22 и практикой TeamOrbit. Материалы покрывают маршрут изменения TeamOrbit от ветки до опубликованной версии: кто решает и кто применяет, право блокировать, Stop hook и advisory `/code-review`, docs drift и генератор reference, release skill с остановкой до tag, продвижение artifact, идемпотентный publish, recovery по состоянию и проверку инструмента вторым пользователем.

**Презентация:** https://ru-claude-code-18-e816.javarush-university.workers.dev/

## Матрица покрытия

| Блок презентации | Где покрыто | Статус |
|---|---|---|
| TeamOrbit: изменение `teamorbit export --timezone`, default UTC; маршрут PR → release → publish | Практика, исходная ситуация и шаги 1–7 | Покрыто |
| Три роли: Claude решает, Claude Code/CI применяют, человек делает merge/tag и выбирает recovery | Лекция 1 (§9); практика, исходная ситуация | Покрыто |
| Gate — зависимость команды; шумный required check на 18 минут и rerun без лога | Лекция 1 (§8); практика, шаг 2 | Покрыто |
| Новая проверка начинает в observe; required только после проверки истории PR и исправления шума | Лекция 1 (§8); практика, шаг 2 | Покрыто |
| Прогон check по последним 20 merge PR в temp git worktree: `would-block`, real drift vs noise, median run | Лекция 1 (§8); практика, шаг 2 | Покрыто |
| Один ложный блок из четырёх — рано для required; блокирует воспроизводимый факт с named owner | Лекция 1 (§8); практика, шаг 2 | Покрыто |
| Право блокировать выдают и отзывают; порог зависит от цены ложного блока и пропущенного риска | Лекция 1 (§8); практика, шаг 2 | Покрыто |
| Кто решает vs кто применяет: prompt/CLAUDE.md/skills vs hooks и manual skills | Лекция 1 (§9); практика, шаг 2 | Покрыто |
| Что можно трогать: classifier auto mode vs deny rules, strict sandbox, managed settings | Лекция 1 (§9); практика, шаг 2 | Покрыто |
| Когда готово: evidence/`/goal`/`/code-review` vs tests, typecheck, Stop hook, CI | Лекция 1 (§9); практика, шаг 2 | Покрыто |
| Последнее слово: сводка Claude vs branch protection и человек, одобряющий merge | Лекция 1 (§9); практика, шаг 2 | Покрыто |
| Блокировать может только правая колонка; `/code-review` finding — lead, не status и не кворум | Лекция 1 (§9, §11); практика, шаг 2 | Покрыто |
| Повторяемую проверяемую находку переносят вправо — в test или check | Лекция 1 (§9, §11); практика, шаг 2 | Покрыто |
| Stop hook как gate: JSON `Stop`, `npm run check:docs 1>&2 || exit 2`, возврат вывода проверки Claude | Лекция 1 (§10); практика, шаг 2 | Покрыто |
| Failure output Stop hook: mismatch, reproduce, owner; Claude исправляет README и проходит check | Лекция 1 (§10); практика, шаг 2 | Покрыто |
| Тот же `npm run check:docs` становится required job в CI; локальный и PR gate не расходятся | Лекция 1 (§10); практика, шаг 2 | Покрыто |
| Ограничения hook: на каждом конце хода (включая вопрос), проверка за секунды; после 8 блоков ход завершается | Лекция 1 (§10); практика, шаг 2 | Покрыто |
| Windows: bash-синтаксис hook требует Git Bash или PowerShell-команды с exit 2 | Лекция 1 (§10); практика, шаг 2 | Покрыто |
| `/code-review`: фоновый субагент с независимым контекстом ревьюит ветку | Лекция 1 (§11); практика, шаг 2 | Покрыто |
| Пример находок: неизвестная `--timezone` падает в UTC с exit 0; `Intl.DateTimeFormat` на каждую строку | Лекция 1 (§11); практика, шаг 2 | Покрыто |
| Обе находки advisory, merge не блокируют; человек выбирает баг vs cleanup | Лекция 1 (§11); практика, шаг 2 | Покрыто |
| Реальный баг закрепляется contract test «неизвестная зона → exit 1» по циклу red → fix | Лекция 1 (§11); практика, шаг 2 | Покрыто |
| Не чинить все находки подряд: ревьюер всегда что-то найдёт | Лекция 1 (§11); практика, шаг 2 | Покрыто |
| Team/Enterprise: managed Code Review на GitHub с neutral check run; локальный `/code-review` на любом плане | Лекция 1 (§11); практика, шаг 2 | Покрыто |
| Docs drift: test suite не ловит, `check:docs` покрывает README/`--help`, но есть runbook и FAQ | Лекция 2 (§7); практика, шаг 1 | Покрыто |
| Источник правды `--help`, поиск `rg` по всем docs, вывод `файл:строка`, цитата, MISMATCH/OK, uncertainty | Лекция 2 (§7); практика, шаг 1 | Покрыто |
| Runbook исправлен после «да», FAQ закрыт человеком (web UI); runbook-пример исполняемый в check:docs | Лекция 2 (§7); практика, шаг 1 | Покрыто |
| Targeted docs checks при изменении CLI/API/config/env; internal refactor README не трогает; docs diff в том же PR | Лекция 2 (§7); практика, шаг 1 | Покрыто |
| Типы знания: reference генерируется из кода; примеры исполняются; migration/trade-off — человек + черновик; changelog fragment — автор PR | Лекция 2 (§8); практика, шаг 1 | Покрыто |
| Просить Claude написать генератор, а не текст; `scripts/gen-cli-docs.mjs` и `docs/cli.md` из `--help` | Лекция 2 (§8); практика, шаг 1 | Покрыто |
| Fragment `changes/1842.added.md`: что изменилось набрасывает Claude, что сломается у пользователя формулирует человек | Лекция 2 (§8); практика, шаг 1 | Покрыто |
| Release skill: `disable-model-invocation: true`, ручной запуск, процедура с остановкой до tag | Лекция 3 (§8); практика, шаг 3 | Покрыто |
| Release skill шаги: release-audit JSON, чтение текста fragments, SemVer с основанием, CHANGELOG, release-notes, package version, branch/commit/PR, без tag/push | Лекция 3 (§8); практика, шаг 3 | Покрыто |
| Детерминированная часть release в `release-audit.mjs`; суждение о version и changelog — в skill | Лекция 3 (§8); практика, шаг 3 | Покрыто |
| Пример `/release`: fragment `added`, но текст описывает breaking change default; proposal v3.0.0 major, альтернатива v2.8.0 minor | Лекция 3 (§8); практика, шаг 3 | Покрыто |
| Tag ставит человек после review proposal, merge и зелёного CI; push tag запускает publish | Лекция 3 (§8); практика, шаг 3 | Покрыто |
| Build once и продвижение artifact: publish не пересобирает пакет, берёт artifact проверенного commit | Лекция 3 (§9); практика, шаг 4 | Покрыто |
| Manifest: commit, artifact filename, integrity; tag обязан быть на manifest commit | Лекция 3 (§9); практика, шаг 4 | Покрыто |
| Tag не на manifest commit / integrity mismatch останавливает publish; потерянный artifact → новый release candidate | Лекция 3 (§9); практика, шаг 4 | Покрыто |
| Идемпотентный publish: state machine читает registry; published/not published/read error — разные состояния | Лекция 3 (§9); практика, шаг 4 | Покрыто |
| Publish state machine: проверка integrity, создание release notes при отсутствии, Done при наличии; concurrency group на версию | Лекция 3 (§9); практика, шаг 4 | Покрыто |
| npm не переиспользует `name@version`; плохая версия → `npm deprecate` + patch; mismatch integrity → stop/escalate | Лекция 3 (§9); практика, шаг 4 | Покрыто |
| Recovery по состоянию: `gh run view --log-failed`, registry integrity, GitHub release; не жать rerun вслепую | Лекция 3 (§10); лекция 5 (§3–5); практика, шаг 5 | Покрыто |
| Состояние package published / integrity matches / tag on commit / release notes missing; варианты rerun или notes only, решение человека | Лекция 3 (§10); практика, шаг 5 | Покрыто |
| Правила recovery: state matches manifest → докатить шаг; mismatch/tag не тот → stop owner; bad published version → dist-tag/deprecate/patch; automation сломана → disable path | Лекция 3 (§10); практика, шаг 5 | Покрыто |
| Bypass фиксирует actor, reason, follow-up; note с причиной, изменением job и owner; бесследный bypass создаёт параллельный release path | Лекция 3 (§10); практика, шаг 5 | Покрыто |
| Выбор инструмента: одноразовая задача — prompt; повтор >3 — script; несколько людей + суждение — skill поверх script; external integration — MCP; team distribution — plugin | Лекция 4 (§1–4, §6); практика, шаги 3, 6 | Покрыто |
| TeamOrbit: `release-audit.mjs` — script без суждения; `/release` — skill поверх него; script пишется по ручному чек-листу | Лекция 4 (§6); практика, шаг 3 | Покрыто |
| Провалы уровней: простой script без README; средний с аргументами без отладки; сложный plugin для задачи script | Лекция 4 (§6); практика, шаг 6 | Покрыто |
| Второй пользователь Mia: `ENOENT .release-state.json` из локального npm script Sam, git-ignored; скрытое окружение автора | Лекция 4 (§6); практика, шаг 6 | Покрыто |
| Исправление: last tag через `git describe --tags --abbrev=0`, удалить файл, README-раздел и `--help` | Лекция 4 (§6); практика, шаг 6 | Покрыто |
| Team asset: README/`--help`, owner, проверка вторым человеком, disable path; пилотирование и метрики — уровень 24 | Лекция 4 (§5–6); лекция 5 (§2); практика, шаг 6 | Покрыто |
| Финальный чек-лист из четырёх вопросов и сводка CHANGE/PR/DOCS/RELEASE/PUBLISH/TOOL | Практика, шаг 7; лекции 1–4 | Покрыто |
| Практика вебинара 18 | `webinar18/practice/` | Покрыто |
| Контрольные вопросы уровня 22 | `webinar18/level22/CONTROL_QUESTIONS.html` | Покрыто |

## Что добавлено при синхронизации

Ничего не удалялось; существующие разделы лекций и практики сохранены, добавлены недостающие блоки презентации:

- **Лекция 1** — разделы 8–11: право блокировать `observe → required` и проверка check на истории PR; таблица «решает Claude / применяется всегда»; Stop hook как gate с конфигурацией, reproduce/owner, лимитом 8 блоков и Windows-оговоркой; advisory `/code-review`, contract test для реального бага и managed Code Review.
- **Лекция 2** — разделы 7–8: docs drift по источнику правды `--help` с `rg`, MISMATCH/OK/uncertainty, исполняемые примеры и targeted docs checks; генератор reference вместо ручного текста, `gen-cli-docs.mjs`, changelog fragment и разделение фактов/суждений.
- **Лекция 3** — разделы 8–10: release skill с `disable-model-invocation: true` и остановкой до tag; SemVer с основанием и чтением текста fragment; продвижение artifact через manifest/commit/integrity; идемпотентный publish как state machine; recovery по состоянию, deprecate/patch, disable path и фиксация bypass.
- **Лекция 4** — раздел 6: `release-audit.mjs` как script и `/release` как skill поверх него; провалы уровней сложности; второй пользователь Mia и скрытый `.release-state.json`; team asset criteria и disable path.
- **Практика** — добавлена отдельная папка `webinar18/practice/` с capstone-заданием TeamOrbit: docs drift, gate policy/Stop hook/code-review, release skill/proposal, manifest/state machine, recovery, tool readiness и финальный чек-лист.
- **Ссылки и навигация** — добавлены ссылка на презентацию, практика и аудит покрытия в README вебинара 18, README уровня 22, главную страницу, корневой `README.md` и `src/main/README.md`.

## Проверка практики

Практика `webinar18/practice/` проверена по блокам презентации:

| Требование презентации | Где в практике | Статус |
|---|---|---|
| Маршрут TeamOrbit и три роли | Исходная ситуация | Покрыто |
| Docs drift и источник правды `--help`, MISMATCH/OK/uncertainty | Шаг 1 | Покрыто |
| Генератор `docs/cli.md`, fragment `changes/1842.added.md` | Шаг 1 | Покрыто |
| Наблюдение check на 20 PR, observe → required, named owner | Шаг 2 | Покрыто |
| Таблица «решает Claude / применяется всегда», Stop hook и `/code-review` | Шаг 2 | Покрыто |
| Contract test для находки и отказ чинить все находки | Шаг 2 | Покрыто |
| Release skill с `disable-model-invocation`, остановка до tag | Шаг 3 | Покрыто |
| Proposal v3.0.0 major с основанием и вариантом minor; tag человеком | Шаг 3 | Покрыто |
| Manifest commit/artifact/integrity и publish без пересборки | Шаг 4 | Покрыто |
| Идемпотентная state machine publish и concurrency group | Шаг 4 | Покрыто |
| Recovery 502: состояние, варианты, решение человека, note | Шаг 5 | Покрыто |
| Mismatch/tag не тот, deprecate/patch, disable path | Шаги 4–5 | Покрыто |
| Второй пользователь Mia и `.release-state.json`, `git describe` | Шаг 6 | Покрыто |
| README/`--help`, owner, second user, disable path | Шаг 6 | Покрыто |
| Финальный чек-лист из четырёх вопросов | Шаг 7 | Покрыто |
| Fallback без Claude/CI/Git/npm | Последняя секция | Покрыто |

## Проверка наполненности

| Лекция | Содержательных разделов | Практика | Ключевые артефакты |
|---|---:|---|---|
| 1. Quality gate как граница решения | 11 | есть | observe/required, Stop hook, `/code-review`, правая колонка |
| 2. Документация как docs-as-code артефакт | 8 | есть | docs drift, генератор reference, fragment |
| 3. Release automation и граница действий | 10 | есть | release skill, manifest/integrity, идемпотентный publish, recovery |
| 4. Скрипт, skill, MCP или plugin | 6 | есть | release-audit script + `/release`, второй пользователь, disable path |
| 5. Automation failure recovery | 5 | есть | failure path, rerun/rollback/disable, postmortem, automation maturity |

- В каждой лекции ровно одна практика на 15–25 минут; она сохранена в конце.
- Отдельная практика вебинара: `webinar18/practice/`.
- 30 контрольных вопросов уровня 22: 25 базовых и 5 прикладных; синхронизированы с лекциями, презентацией и практикой.
- HTML валиден, относительные ссылки проверены.
- Нет реальных секретов и production-данных.

## Остаточные ограничения

- Точный синтаксис и доступность `/code-review`, managed Code Review на GitHub, Stop hook shell-настроек и флагов Claude Code зависят от версии и плана; в лекциях указано сверяться с актуальной документацией.
- Имена версий actions/CLI и формат manifest в примерах ориентировочные; в реальном репозитории их закрепляют по актуальным SHA и проверяют.
- `ubuntu-latest` и внешние сервисы остаются moving parts; воспроизводимость управляемых inputs не равна bit-for-bit образу машины.
- GitHub Actions, Claude CLI, npm и `gh` в практике могут быть заменены явно помеченной симуляцией; критерии проверки не меняются.
- Презентация остаётся источником верхнего уровня; при её обновлении матрицу нужно пересобрать.

## Итог

Уровень 22 покрывает презентацию вебинара 18: право блокировать и observe → required, разделение «решает Claude / применяется всегда», Stop hook как gate, advisory `/code-review`, docs drift и генератор reference, release skill с остановкой до tag, продвижение artifact и идемпотентный publish, recovery по состоянию, выбор инструмента script/skill/MCP/plugin и проверку вторым пользователем. Все пять лекций, практика TeamOrbit, 30 контрольных вопросов и аудит покрытия собраны.

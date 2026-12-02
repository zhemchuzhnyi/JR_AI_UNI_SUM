# Покрытие вебинара 12

Сверка презентации вебинара 12 «Параллельная работа, pipelines, checkpoints и метрики» с пятью лекциями уровня 16, практикой контент-фабрики и контрольными вопросами. Материалы покрывают содержательные блоки презентации и дополняют их инженерными деталями.

**Презентация:** https://ru-claude-code-12-de00.javarush-university.workers.dev/#slide-1

## Матрица покрытия

| Блок презентации | Где покрыто | Статус |
|---|---|---|
| Маршрут задачи: baseline → два трека → merge/review → script → metrics | Лекции 1, 5 | Покрыто |
| Когда параллельность окупается: независимая цель, зона файлов, проверяемый финиш | Лекции 1, 2 | Покрыто |
| Baseline одной сессией; `/usage`, время и токены | Лекция 5, практика | Покрыто |
| Два трека в worktrees; `claude -w`, `.claude/worktrees/...` | Лекция 1 | Покрыто |
| Общий `.git`, approvals, порты и локальная БД при worktrees | Лекция 1 | Покрыто |
| Фоновые сессии `--bg --worktree` и сигналы `git -C` | Лекция 1 | Покрыто |
| Agent view показывает сессию, но не ветку; commit перед удалением | Лекция 1 | Покрыто |
| Semantic conflict: зелёные треки ломают общий contract | Лекция 3 | Покрыто |
| Integration test должен существовать до merge | Лекция 3 | Покрыто |
| Accept, split, reject и cherry-pick по ownership/evidence | Лекции 1, 3 | Покрыто |
| Pipeline начинается с артефакта | Лекция 2 | Покрыто |
| `evidence_map`, `plan`, `changed_files`, `test_output`, `risk_list` | Лекция 2 | Покрыто |
| Pipeline как скрипт `claude -p` с JSON-артефактами | Лекция 2 | Покрыто |
| `--allowedTools`, `--permission-mode dontAsk`, `--max-turns`, `--output-format json` | Лекция 2 | Покрыто |
| `LIMIT=3`, resume по принятым JSON | Лекция 2 | Покрыто |
| `/batch` как альтернатива скрипту | Лекция 2 | Покрыто |
| Checkpoint и approval; `permissions.ask` для `git push` | Лекция 4 | Покрыто |
| `/rewind` не откатывает Bash-only, другие сессии и субагентов | Лекция 4 | Покрыто |
| Метрики: скорость, качество, стоимость, rework | Лекция 5 | Покрыто |
| Источники: `/usage`, JSON `claude -p`, `/insights` | Лекция 5 | Покрыто |
| `metrics.md` и `verdict` | Лекция 5, практика | Покрыто |
| `metric → action` | Лекция 5 | Покрыто |
| Сводный `parallel-session-log.md`, включая rejected tracks | Лекции 1, 5 | Покрыто |
| Практика: контент-фабрика, spec/draft, approve/reject, publish once | `webinar12/practice/` | Покрыто |
| Практика: resume, baseline и metrics | `webinar12/practice/` | Покрыто |
| Практика: fallback без Claude Code | `webinar12/practice/` | Покрыто |
| Контрольные вопросы по уровню 16 | `level16/CONTROL_QUESTIONS.html` | Покрыто |

## Что добавлено при синхронизации

Ничего не удалялось; добавлены отсутствующие блоки презентации:

- **Лекция 1** — маршрут baseline → tracks → merge/review → script → metrics; `claude -w` и `.claude/worktrees/...`; общий `.git`, approvals, порты и БД; фоновые сессии и agent view.
- **Лекция 2** — pipeline как скрипт `claude -p`; флаги, JSON-артефакты, `LIMIT=3`, `/batch`; сбой и resume по принятым стадиям.
- **Лекция 3** — integration test должен существовать до merge.
- **Лекция 4** — approval на `git push`, `dontAsk` как запрет, ограничения `/rewind`, git-коммит как точка отката.
- **Лекция 5** — baseline, `/usage`, JSON `claude -p`, `/insights`, предупреждение про list price.

## Проверка наполненности

| Лекция | Содержательных разделов | Практика | Ключевые артефакты |
|---|---:|---|---|
| 1. Worktree workstreams | 8 | есть | `track-*.md`, `parallel-session-log.md` |
| 2. Agent pipeline | 8 | есть | `evidence_map.md`, `plan.md`, `test_output.md`, `risk_list.md` |
| 3. Конфликты и merge | 6 | есть | `CONFLICT_LOG.md`, `parallel-session-log.md` |
| 4. 3-layer review | 8 | есть | `CHECKPOINTS.md`, runtime-лог |
| 5. Метрики | 6 | есть | `metrics.md`, `metric_to_action.md`, `parallel-session-log.md` |

- В каждой лекции ровно одна практика на 15–25 минут.
- 30 контрольных вопросов: 25 базовых и 5 прикладных.
- Отдельная практика вебинара: `webinar12/practice/`.
- HTML валиден, относительные ссылки проверены.
- Нет реальных секретов и production-данных.

## Остаточные ограничения

- Флаги `claude -p`, `-w`, `--bg`, `/batch`, `/usage`, `/insights` зависят от версии Claude Code.
- Agent team, worktree и фоновые сессии могут отличаться по интерфейсу и поведению между версиями.
- `/rewind` покрывает только часть изменений; универсальная точка отката — git.
- Доллары в `/usage` — оценка по list price, а не счёт.
- Презентация остаётся источником верхнего уровня; при её обновлении матрицу нужно пересобрать.

## Итог

Уровень 16 покрывает презентацию вебинара 12: worktree workstreams, baseline, два трека, semantic conflicts, merge-стратегии, artifact pipeline, скриптовый pipeline, resume, checkpoints/approval и метрики. Все пять лекций, 30 вопросов и практика контент-фабрики собраны.

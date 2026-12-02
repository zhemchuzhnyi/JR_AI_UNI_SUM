# Уровень 16 — контрольные вопросы

Контрольный блок по 5 лекциям уровня 16: 30 открытых вопросов с короткими ответами и ссылками на конспекты. 25 базовых покрывают worktree workstreams, agent pipeline, конфликты, 3-layer review и метрики, 5 прикладных — практические сценарии.

## Лекция 1 — worktree workstreams

1. **Какое safe default и что такое параллельный workstream?**<br>
   По умолчанию — одна сессия Claude; параллельность нужно оправдать задачей. Workstream — отдельный трек со своей целью, веткой, worktree, сессией и понятным финалом. Ключевое слово — независимый: если нельзя назвать результат, файлы и стоп-сигнал, трек запускать рано.<br>
   → [Лекция 1](lecture1/index.html)

2. **Какие четыре уровня нельзя смешивать в параллельной работе?**<br>
   Сессия/агент выполняет работу, но не хранит историю проекта. Worktree даёт файловую изоляцию, но не заменяет Git и не принимает решения. Git хранит коммиты и diff, но не понимает бизнес-смысл. Человек утверждает план, читает diff и решает merge/reject/split.<br>
   → [Лекция 1](lecture1/index.html)

3. **Что делает `git worktree add -b feature/x ../path` и какая изоляция у worktree?**<br>
   Создаёт ветку `feature/x`, отдельную рабочую директорию `../path` и переключает её на эту ветку. История и объекты Git общие, файлы на диске разные. Изоляция только файловая: `.git`, permission approvals, порты и локальная БД остаются общими; на Windows approvals могут быть отдельными.<br>
   → [Лекция 1](lecture1/index.html)

4. **Какие сигналы использовать для мониторинга трека и как запускать фоновую сессию?**<br>
   `git status --short` — незакоммиченная работа; `git diff --stat` — размер и зона diff; `git log --oneline main..HEAD` — что закоммичено; targeted tests — проходят ли проверки; запись в логе трека. Фон: `claude --bg --worktree promo-fix "..."`, затем те же `git -C .claude/worktrees/promo-fix ...` команды. Agent view показывает, что сессия жива, но не заменяет ветку и тесты.<br>
   → [Лекция 1](lecture1/index.html)

5. **Какие решения по треку и cleanup обязательны?**<br>
   Accept, cherry-pick, split или reject; решение фиксируется в `parallel-session-log.md`. Cleanup: сохранить полезные артефакты, `git worktree remove`, `git branch -d` для слитой ветки, `git worktree prune`. Незакоммиченные изменения Git не даст удалить молча — это правильный сигнал решить их судьбу.<br>
   → [Лекция 1](lecture1/index.html)

## Лекция 2 — agent pipeline

6. **Почему pipeline начинается с артефактов, а не с агентов?**<br>
   Артефакт переживает автора, сессию, перезапуск и смену контекста. `evidence_map.md`, `plan.md`, `changed_files.md`, `test_output.md`, `risk_list.md` — эстафетная палочка между этапами. Pipeline задаёт вход и выход, а не набор актёров.<br>
   → [Лекция 2](lecture2/index.html)

7. **На какие пять вопросов должен отвечать хороший handoff?**<br>
   Цель этапа, вход, конкретный результат, оставшиеся неясности и ожидаемый следующий шаг. Неясности особенно важны: если их не зафиксировать, они переедут в следующий этап скрытой ошибкой.<br>
   → [Лекция 2](lecture2/index.html)

8. **Чем `AGENT_HANDOFF_CONTRACT.md` отличается от `evidence_map.md` и `plan.md`?**<br>
   Контракт живёт в Workflow Kit и задаёт форму handoff: роль, что берёт, что возвращает, стоп-условие, запреты. `evidence_map.md`, `plan.md`, `test_output.md` — экземпляры для конкретного трека с содержимым: фактами, планом, результатами. Шаблон и экземпляр — не одно и то же.<br>
   → [Лекция 2](lecture2/index.html)

9. **Как устроен pipeline как скрипт на `claude -p`?**<br>
   Стадии plan → edit → check, между ними JSON-файлы в `run/`. Узкие `--allowedTools` ограничивают запись, `--permission-mode dontAsk` отклоняет подтверждения, `--max-turns` ставит потолок, `--output-format json` сохраняет ответ и расход. `LIMIT=3` сначала, потом остальные. `/batch` — альтернатива с планом и фоновыми субагентами, но меньшим контролем.<br>
   → [Лекция 2](lecture2/index.html)

10. **Как работает resume после сбоя стадии?**<br>
   Повторный запуск пропускает принятые файлы по их JSON, не трогает принятую стадию edit и перезапускает только упавшую check. Повторный проход стоит один `claude -p`, а не тридцать. Точка отката для скрипта — git-коммит перед запуском.<br>
   → [Лекция 2](lecture2/index.html)

## Лекция 3 — конфликты и merge

11. **Что такое семантический конфликт?**<br>
   Конфликт не строк, а моделей мира: каждый трек локально зелёный, Git мержит текст без markers, но вместе поведение ломается. Пример: checkout округляет каждую строку, promo считает скидку от неокруглённой суммы, integration test получает 1798 вместо 1799.<br>
   → [Лекция 3](lecture3/index.html)

12. **По каким критериям выбирать доверенный результат?**<br>
   Ownership — чей трек владеет спорной областью; scope discipline — не вышел ли трек за границы; evidence — тесты, логи, небольшой diff; цена ошибки — сколько стоит неправильный merge. Красноречие и уверенный тон не критерии.<br>
   → [Лекция 3](lecture3/index.html)

13. **В каком порядке разбирать конфликт?**<br>
   Сначала diff каждого трека с main, затем diff треков между собой, затем ownership и scope, затем tests/logs/артефакты, и только потом решение accept, cherry-pick, split или reject. Начинать с merge tool — путать симптом с причиной.<br>
   → [Лекция 3](lecture3/index.html)

14. **Когда уместен `git cherry-pick`?**<br>
   Когда полезна только часть ветки и внутри есть изолированный безопасный коммит. Пример: promo-трек принёс плохой рефакторинг, но хорошие тесты — забираем только коммит с тестами, остальное в follow-up или reject. Это не способ спасти всю ветку.<br>
   → [Лекция 3](lecture3/index.html)

15. **Зачем фиксировать конфликт в артефакте и о чём он сигналит?**<br>
   В `parallel-session-log.md` фиксируются тип конфликта, trusted output, решение, причина и follow-up. Повторяющийся конфликт сигналит о проблеме выше: нечёткий scope, плохой ownership, отсутствие integration/contract checks на стыке зон.<br>
   → [Лекция 3](lecture3/index.html)

## Лекция 4 — 3-layer review

16. **Чем checkpoint отличается от quality gate?**<br>
   Checkpoint — точка осознанного перехода, где кто-то принимает решение: одобрить план, разрешить edits, merge, deploy. Quality gate — барьер на проверках: tests, build, lint, smoke, no-secrets. Checkpoint отвечает «кто решает», gate — «что должно пройти».<br>
   → [Лекция 4](lecture4/index.html)

17. **Какие три слоя review и кто в них участвует?**<br>
   Layer 1 — локально до commit/push: автор и reviewer-agent/свежий контекст. Layer 2 — CI и quality gates: автоматические проверки и при необходимости AI review. Layer 3 — команда и рискованные действия: человек, владелец зоны, тимлид.<br>
   → [Лекция 4](lecture4/index.html)

18. **Что входит в Layer 1?**<br>
   Plan approved before edits, scope confirmed для трека, diff reviewed before commit, targeted checks passed locally. Reviewer-agent помогает увидеть scope creep и пробелы, но не «принимает PR»: человек читает diff и решает.<br>
   → [Лекция 4](lecture4/index.html)

19. **Что входит в Layer 2 и как относиться к hooks?**<br>
   Tests по модулю, build, lint/types, smoke, no-secrets. AI review — дополнение, не замена. Hooks могут блокировать (no-secrets) или помогать (format); blocking и non-blocking — разные роли. Gate, который никогда не падает или шумит, бесполезен.<br>
   → [Лекция 4](lecture4/index.html)

20. **Что относится к Layer 3, и в чём предел hooks и `/rewind`?**<br>
   Merge в main, deploy, config/secrets, destructive commands, внешние write-actions; нужен конкретный владелец зоны. Hook может остановить, но не одобрить. `/rewind` не откатывает Bash-only правки, другие сессии и правки субагентов; точка отката — git-коммит.<br>
   → [Лекция 4](lecture4/index.html)

## Лекция 5 — метрики

21. **Какие четыре оси пользы AI-workflow?**<br>
   Скорость (time to first plan, working diff, PR-ready), качество (tests/CI/review/iterations/manual corrections), стоимость (tokens, шум, overhead), rework (rollback, extra PR, post-merge fixes). Rework — самая честная ось.<br>
   → [Лекция 5](lecture5/index.html)

22. **Зачем нужен baseline и как его снимать?**<br>
   Baseline — та же работа одной сессией последовательно, чтобы было с чем сравнить параллельность. Он живёт в worktree от того же коммита main. `/usage` даёт время и токены; не делайте `/clear` до конца замера; human edits считайте сразу.<br>
   → [Лекция 5](lecture5/index.html)

23. **Откуда брать сигналы и в чём ограничение стоимости?**<br>
   Session logs/handoff, Git (`status`, `diff --stat`, `log`), tests/CI, review notes. `/usage` и JSON `claude -p` дают время/токены; `/insights` показывает трение без чисел. Доллары — оценка по list price, а не счёт; сравнивайте время и токены.<br>
   → [Лекция 5](lecture5/index.html)

24. **Какие поля входят в `metrics.md` и что означает verdict?**<br>
   Track, time_to_first_plan, time_to_working_diff, iterations, tests_pass, ci_pass, diff_size, conflicts, manual_corrections, rework_after_merge, cost_signal, verdict. Verdict — инженерное решение по числам: justified, net negative или needs tuning.<br>
   → [Лекция 5](lecture5/index.html)

25. **Как работает `metric → action` и сводный журнал?**<br>
   Правила: conflicts → reduce parallelism/re-split ownership; huge diff → decompose/split PR; repeated iterations → improve spec/fresh session; high cost low value → fewer agents/plugins; post-merge issues → stronger tests/gates. `parallel-session-log.md` включает принятые и отклонённые треки и читается в связке осей.<br>
   → [Лекция 5](lecture5/index.html)

## Прикладные сценарии

26. **Как запустить два трека в worktrees и что остаётся общим?**<br>
   `claude -w checkout-refactor` и `claude -w promo-fix` создают worktrees под `.claude/worktrees/...`. Общими остаются `.git`, permission approvals (с нюансом Windows), порты и локальная БД; файлы изолированы. Ветки обычно от default branch, без remote — от локального HEAD.<br>
   → [Лекция 1](lecture1/index.html)

27. **Как отправить трек в фон и не потерять его результат?**<br>
   `claude --bg --worktree promo-fix "..."`; сигналы через `git -C .claude/worktrees/promo-fix status/diff/log`; agent view показывает сессию, но не ветку. Agent view удаляет worktree вместе с сессией — сначала commit. Env для gateway держите в settings, не только в shell.<br>
   → [Лекция 1](lecture1/index.html)

28. **Когда выбрать скрипт `claude -p`, а когда `/batch`?**<br>
   Скрипт даёт контроль над порядком, `LIMIT`, JSON-следами и resume; `/batch` даёт план и параллельных субагентов в worktrees, но меньше рычагов. Механику вроде переименования в 30 файлах лучше вести скриптом; исследование — не этот случай.<br>
   → [Лекция 2](lecture2/index.html)

29. **Как approval на push и `dontAsk` связаны с откатом?**<br>
   `permissions.ask` с `Bash(git push *)` спрашивает в интерактивной сессии; в `dontAsk` то же правило становится запретом. `/rewind` не покрывает Bash-only правки, другие сессии и субагентов; перед скриптом нужен git-коммит как точка отката.<br>
   → [Лекция 4](lecture4/index.html)

30. **Как практика предлагает сравнивать baseline и parallel run?**<br>
   Baseline одной сессией и parallel run на том же source; сравнить полноту, ошибки, wall, tokens, human edits и rework. Verdict — `parallel helped`, `single-agent better` или `inconclusive` с evidence. Один A/B-запуск — сигнал, не доказательство.<br>
   → [Практика вебинара](../practice/index.html)

## Статус

- 30 вопросов покрывают все 5 лекций уровня 16 и практику вебинара.
- Вопросы синхронизированы с презентацией вебинара 12.
- Практика вебинара: [Контент-фабрика](../practice/index.html).
- Аудит покрытия: [COVERAGE.md](../COVERAGE.md).
- При изменении лекций этот файл нужно обновлять вместе с ними.

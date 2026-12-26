# Уровень 22 — контрольные вопросы

Контрольный блок по 5 лекциям уровня 22: 30 открытых вопросов — 25 базовых и 5 прикладных сценариев — с короткими ответами и ссылками на конспекты. Вопросы покрывают quality gate, docs-as-code, release automation, выбор инструмента и automation failure recovery.

## Лекция 1 — Quality gate как граница решения

1. **В чём ключевое различие между verification harness и quality gate?**<br>
    Harness — инструменты обратной связи во время работы (tests, lint, build, typecheck); quality gate — граница решения на PR/merge/release/demo, которая останавливает или пропускает change. Падение harness разработчик чинит локально, падение gate останавливает изменение.<br>
    → [Лекция 1](lecture1/index.html)

2. **К какому слою review-модели относится quality gate и чем он не является?**<br>
    Quality gate относится к Layer 2 review — CI/gate review. Это не L2 verification (дизайн тестов) и не L4 verification (CI-интеграция сенсоров); gate — решение поверх evidence, а не сами тесты.<br>
    → [Лекция 1](lecture1/index.html)

3. **Какие проверки составляют первый deterministic-слой quality gate?**<br>
    Build/compile/type-check, unit/integration tests, lint/formatting и secret scan; иногда dependency audit, если он должен блокировать. Coverage delta и тяжёлые smoke/exploratory проверки чаще informational/manual.<br>
    → [Лекция 1](lecture1/index.html)

4. **Какой статус у AI-assisted semantic review и почему?**<br>
    Advisory/informational, не must-pass. Semantic review не детерминирован и может давать ложноположительные findings; его нужно прочитать и осмыслить, но автоматическое вето он не даёт — ручной стоп решает человек.<br>
    → [Лекция 1](lecture1/index.html)

5. **Что должно содержать сообщение об ошибке explainable gate по контракту из лекции?**<br>
    `check` (имя проверки), `status` (`failed`), `evidence` (лог/отчёт/артефакт), `likely cause` и `rerun condition`. Из сообщения должно быть понятно, что упало, где доказательства, в чём вероятная причина и когда rerun имеет смысл.<br>
    → [Лекция 1](lecture1/index.html)

## Лекция 2 — Документация как docs-as-code артефакт

6. **Чем docs-as-code отличается от обычной генерации документации?**<br>
    Обычная генерация стремится написать убедительный текст; docs-as-code поддерживает актуальность инженерного артефакта по источнику истины — коду, scripts, config, логам и реальным командам. Документация живёт в репозитории, проходит diff/review и проверяется в PR и gate.<br>
    → [Лекция 2](lecture2/index.html)

7. **Какие документы Commerce OS вести как код и какие тексты автоматизировать опасно?**<br>
    Delivery artifacts: README/setup, API docs, runbook, onboarding note и changelog fragment. ADR, postmortem и рассуждения о компромиссах автоматизировать полностью опасно — Claude помогает со структурой, но решение остаётся за человеком.<br>
    → [Лекция 2](lecture2/index.html)

8. **По каким трём опорам проверяется delivery-документация?**<br>
    По коду, командам и фактическому поведению. Не совпала хотя бы одна опора — это ошибка в репозитории; проверки по файлам иногда мало, нужен хотя бы один реальный шаг выполнения.<br>
    → [Лекция 2](lecture2/index.html)

9. **Какая роль Claude в docs-as-code считается правильной?**<br>
    Проверяющий редактор и помощник по сверке: ищет расхождения, предлагает минимальный diff, ссылается на файл-источник и помечает «не проверено». Он не должен придумывать endpoints, env vars, команды и шаги восстановления.<br>
    → [Лекция 2](lecture2/index.html)

10. **Почему правка документации входит в тот же PR и что проверяет docs-секция quality gate?**<br>
    Reviewer должен видеть причину и следствие рядом; docs diff описывает тот же change. Gate проверяет README/runbook при смене команд/env/routes, API docs при смене response, примеры на чистом окружении и отсутствие секретов.<br>
    → [Лекция 2](lecture2/index.html)

## Лекция 3 — Release automation и граница действий

11. **На какой вопрос отвечают границы PR → main и main → release?**<br>
    PR → main отвечает, можно ли безопасно принять изменение в основную ветку. Main → release отвечает, какой набор принятых изменений считается новой версией и как зафиксировать его — changelog, тег, release notes, rollback note.<br>
    → [Лекция 3](lecture3/index.html)

12. **Что относится к артефактам релиза, а что — к действиям?**<br>
    Claude готовит артефакты: черновик CHANGELOG, сводку merged PR, предложение версии, release notes и основу rollback note. Действия — создать тег, опубликовать artifact, запустить publish job — только после согласования человеком; production deploy и destructive-операции не автоматизируются.<br>
    → [Лекция 3](lecture3/index.html)

13. **Что считается minor-изменением по semver и кто принимает финальное решение о версии?**<br>
    Minor — новая возможность без ломающих изменений: 1.5.2 → 1.6.0 (patch — исправление, major — breaking change). Claude может предложить версию и объяснить выбор, но финальное решение о breaking change принимает человек.<br>
    → [Лекция 3](lecture3/index.html)

14. **Зачем release-skill ставит `disable-model-invocation: true` и чем заканчивается его работа?**<br>
    Release — зона высокого риска: tag запускает publish, а опубликованную версию не переписать. Skill запускается только человеком, готовит proposal (version/changelog/notes/PR) и останавливается до tag; tag ставит человек после review, merge и зелёного CI.<br>
    → [Лекция 3](lecture3/index.html)

15. **Что должно быть в rollback note и почему это артефакт, а не действие?**<br>
    Last known good tag, revert path, data impact и owner. Claude помогает собрать черновик, но корректность проверяет человек; документ делает релиз обратимым и сохраняет знание команды вне голов.<br>
    → [Лекция 3](lecture3/index.html)

## Лекция 4 — Скрипт, skill, MCP или plugin

16. **Как выбрать минимально достаточный инструмент по лестнице из лекции?**<br>
    Одноразовая задача — вручную; повторяемая личная механика — script; командный workflow — skill; живые данные внешнего сервиса — MCP; упаковка и распространение между repo — plugin. Не делайте plugin для того, что решает простой скрипт.<br>
    → [Лекция 4](lecture4/index.html)

17. **Почему helper-скрипт вроде `changed-modules.sh` — supporting tool, а не quality gate?**<br>
    У него детерминированный вход и механический понятный выход; он ускоряет review, но не заменяет решение человека. В QUALITY_GATES его отмечают как informational, а автоматизация сама по себе не делает инструмент must-pass gate.<br>
    → [Лекция 4](lecture4/index.html)

18. **Чем script отличается от skill в случае release-notes?**<br>
    Скрипт отвечает за механику и сбор сырых данных (например, merged PR), skill — за структуру мышления и форму результата (user-facing изменения, внутренние изменения, риски). Они работают в паре, project-level skill достаточен для одной команды.<br>
    → [Лекция 4](lecture4/index.html)

19. **В чём ключевое различие между MCP и plugin?**<br>
    MCP отвечает за контролируемый доступ к живым внешним данным или действиям. Plugin отвечает за упаковку, versioning и распространение уже полезного workflow между репозиториями и командами; MCP не для упаковки, plugin не для доступа к данным.<br>
    → [Лекция 4](lecture4/index.html)

20. **Что входит в tool-readiness checklist и что показала история с Mia?**<br>
    README с примером, явный owner, проверка вторым человеком, стабильный интерфейс, disable path. Второй пользователь Mia вскрыла скрытую зависимость `.release-state.json` из личного npm script; исправление — `git describe --tags --abbrev=0`, удалить файл, добавить README/`--help`.<br>
    → [Лекция 4](lecture4/index.html)

## Лекция 5 — Automation failure recovery

21. **Почему автоматизация ломает громче ручной работы и что такое failure path?**<br>
    Ошибка автоматизации воспроизводится быстро и для всех. Failure path — заранее описанный маршрут реакции: какие логи читать, когда rerun, когда rollback, как временно выключить слой и кто решает.<br>
    → [Лекция 5](lecture5/index.html)

22. **Что должно быть в recovery-карте каждого слоя в QUALITY_GATES.md?**<br>
    Owner, logs/job, когда допустим rerun, что считать rollback и какой disable path. Блокирующий слой нельзя просто выключить — его чинят; advisory слой деградирует управляемо через переключатель.<br>
    → [Лекция 5](lecture5/index.html)

23. **Почему сначала классификация сбоя, а потом лечение? Какой triage-запрос дать Claude?**<br>
    Симптом не равен причине: flaky, регрессия, дефект hook, ложный AI finding, неверный release artifact и различие local/CI лечатся по-разному. Triage-запрос просит тип, вероятную причину, evidence, уместное действие rerun/rollback/disable и минимальный шаг, с пометкой «Код не меняй».<br>
    → [Лекция 5](lecture5/index.html)

24. **Чем отличаются rerun, rollback и disable и что делать при стабильных ложноположительных AI findings?**<br>
    Rerun — повтор при временном/flaky сбое; rollback — возврат к рабочему состоянию; disable — временное выключение automation. При стабильных ложных findings точечно выключают проблемный specialization (например, security-reviewer), сужают scope/prompt и возвращают, а не сносят весь review.<br>
    → [Лекция 5](lecture5/index.html)

25. **На какие четыре вопроса отвечает короткий postmortem note и что значит automation maturity as system?**<br>
    Что случилось, как заметили, что сделали, что изменили в системе после сбоя. Зрелая автоматизация — система из скрипта/job, gate, логов, rollback, owner и recovery path, а не просто «скрипт, который вроде работает».<br>
    → [Лекция 5](lecture5/index.html)

## Прикладные сценарии

26. **Новая проверка CI даёт один ложный блок на четыре PR. Что делать по презентации?**<br>
    Оставить её в observe, а не required. Claude может прогнать check по последним 20 merge PR в отдельном git worktree и вернуть would-block, real drift vs noise и median run; один ложный блок — рано для required, сначала чинят checker, затем выдают право с named owner.<br>
    → [Лекция 1](lecture1/index.html) и [Лекция 5](lecture5/index.html)

27. **Claude говорит «готово» после зелёного npm test, но Stop hook возвращает FAIL check:docs. Что это значит и какие ограничения у hook?**<br>
    Правая колонка — hook/CI — применяется всегда и не даёт завершить ход с красной проверкой; Claude читает mismatch/reproduce/owner, чинит README и проходит check снова. Hook должен быть быстрым на каждом конце хода, после 8 блоков без tool call ход завершается сам, на Windows нужен Git Bash или PowerShell-команда с exit 2.<br>
    → [Лекция 1](lecture1/index.html)

28. **`/code-review` нашёл падение неизвестной timezone в UTC и лишнее создание Intl.DateTimeFormat на строку. Как поступить?**<br>
    Обе находки advisory и merge не блокируют; человек выбирает настоящий баг (неизвестная зона) и cleanup. Баг закрепляют contract test «неизвестная зона → exit 1 и имя зоны» по циклу red → fix; все находки подряд не правят. Проверяемую находку переносят в required test/check.<br>
    → [Лекция 1](lecture1/index.html)

29. **Publish v3.0.0 упал на создании GitHub release с HTTP 502, но пакет уже в registry и integrity совпадает с manifest. Что делать?**<br>
    Claude собирает состояние: package published, tag на manifest commit, release notes отсутствуют; человек выбирает rerun (безопасен, потому что publish сначала читает registry) или создать только release notes. При mismatch integrity/не том commit — stop и owner; плохую версию не переопубликовать: dist-tag/deprecate + patch.<br>
    → [Лекция 3](lecture3/index.html) и [Лекция 5](lecture5/index.html)

30. **После добавления `teamorbit export --timezone` нужно обновить README, runbook и FAQ. Как организовать docs-сверку и генерацию reference?**<br>
    Взять источник правды `teamorbit export --help`, попросить Claude сравнить упоминания через rg и вернуть файл:строка, цитату, MISMATCH/OK и неуверенность; runbook исправить, FAQ закрыть человеком. Reference `docs/cli.md` генерировать из `--help` (`gen-cli-docs.mjs`), а fragment изменения пишет человек с описанием того, что сломается у пользователей.<br>
    → [Лекция 2](lecture2/index.html)

## Статус

- 30 вопросов покрывают все 5 лекций уровня 22: 25 базовых и 5 прикладных сценариев.
- Вопросы синхронизированы с презентацией вебинара 18 и практикой TeamOrbit.
- При изменении лекций этот файл нужно обновлять вместе с ними.

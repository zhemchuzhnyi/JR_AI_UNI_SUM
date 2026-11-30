# Уровень 15 — контрольные вопросы

Контрольный блок по 5 лекциям уровня 15: 30 открытых вопросов с короткими ответами и ссылками на конспекты. 25 базовых вопросов покрывают пять лекций, 5 прикладных — fork/join, agent view, практику и границы multi-agent.

## Лекция 1 — уровни параллельности

1. **Какое safe default правило по параллельности предлагает курс?**<br>
   По умолчанию — один Claude в одной основной сессии. Параллельность нужно оправдать задачей: независимыми потоками, разделяемым ownership, отдельной проверкой, safety net и ресурсом на human decisions. Маленькая, последовательная или неясная задача остаётся в одной сессии, возможно с plan mode.<br>
   → [Лекция 1](lecture1/index.html)

2. **Чем plan mode принципиально отличается от subagent?**<br>
   plan mode — режим ограничения внутри той же основной сессии: одна нить разговора, исследование без edits. Subagent — отдельная роль с собственным context window, которая возвращает в main session сжатый результат с evidence. Plan mode отвечает «как работать дальше здесь», subagent — «кому отдать отдельный кусок работы».<br>
   → [Лекция 1](lecture1/index.html)

3. **Зачем нужен worktree и чем он отличается от context isolation?**<br>
   worktree изолирует файлы, ветку и Git-состояние для параллельных или рискованных edits. Отдельная сессия защищает историю рассуждений и контекст, subagent — main session от лишнего исследования. Если параллельность касается edits, почти всегда нужен worktree.<br>
   → [Лекция 1](lecture1/index.html)

4. **Из чего складывается coordination cost?**<br>
   Контекст, время на handoff, Git-стоимость, review-нагрузка, token cost и cognitive load. Формула курса: more agents create coordination cost; use them only when parallelism is real and verification is clear.<br>
   → [Лекция 1](lecture1/index.html)

5. **Какие четыре модели координации выделяет презентация?**<br>
   subagents (план держит lead session), agent view (план у человека, несколько полных сессий), agent teams (lead + mailbox и shared task list, если включён) и dynamic workflows (JavaScript script для повторяемой orchestration). Наблюдать помогают `/tasks`, `claude agents`, `/workflows`.<br>
   → [Лекция 1](lecture1/index.html)

## Лекция 2 — правила и антикритерии

6. **Какие пять вопросов входят в fitness check перед multi-agent?**<br>
   Есть ли независимые потоки работы; можно ли разделить ownership; можно ли проверить результат каждой роли отдельно; есть ли safety net; есть ли ресурс на промежуточные human decisions. Если хотя бы один ответ «нет», остаётесь в single-agent или сначала усиливаете safety net.<br>
   → [Лекция 2](lecture2/index.html)

7. **Какой вопрос fitness check новички особенно часто забывают?**<br>
   Пятый — human bandwidth. Параллельная работа требует времени читать промежуточные результаты, сверять assumptions и принимать решения. Если некогда читать три отчёта, multi-agent превращается в отложенную путаницу.<br>
   → [Лекция 2](lecture2/index.html)

8. **Что такое shared state как антикритерий multi-agent?**<br>
   Ситуация, когда роли называются по-разному, но работают на одной изменяемой поверхности: один файл или модуль, общий DTO, незафиксированный API-контракт. Пример: один рефакторит `OrderRefundService`, второй пишет characterization tests на поверхность, которую первый меняет. Формально ownership разделён, фактически потоки не независимы.<br>
   → [Лекция 2](lecture2/index.html)

9. **Когда multi-agent честно окупается?**<br>
   Когда workstreams действительно независимы, ownership разделяется по территориям, результат каждой роли проверяется отдельно, safety net есть, а человек успевает принимать промежуточные решения. Примеры: backend/UI/tests после contract freeze; конкурирующие read-only гипотезы; независимые read-only review-ракурсы.<br>
   → [Лекция 2](lecture2/index.html)

10. **Что фиксирует короткий fitness check и какой verdict он поддерживает?**<br>
   Task, size, workstreams_independent, ownership_split_by, tests_available, shared_state_risk и verdict. Verdict — `single-agent` или `multi-agent`; для multi-agent дополнительно нужны split и human checkpoint. Запись можно держать в `PLAN.md`, issue note или PR.<br>
   → [Лекция 2](lecture2/index.html)

## Лекция 3 — agent teams

11. **Как курс определяет agent team?**<br>
   Это организованная схема с координирующей ролью, участниками в отдельных контекстах, общим слоем координации и явными точками возврата результата человеку. Не «несколько сессий» и не «дважды вызванный subagent».<br>
   → [Лекция 3](lecture3/index.html)

12. **Почему изолированные контексты teammates — не общая память?**<br>
   Находка одного участника не становится автоматически известна остальным. Её нужно передать через summary, shared task list, handoff или решение lead. Общая доска — доска, а не коллективный разум; результаты поднимаются в точку координации и возвращаются к человеку.<br>
   → [Лекция 3](lecture3/index.html)

13. **Почему human checkpoint не убирается даже у «умной» team?**<br>
   Человек отвечает за trade-offs, риск, merge и финальный шаг. Team может параллелить исследование и собирать evidence, но решение «пишем код», «мержим», «затрагиваем refund flow» остаётся за человеком. Agent team без checkpoint — перенос риска в туманную зону.<br>
   → [Лекция 3](lecture3/index.html)

14. **Какие практические ограничения agent team нужно знать до запуска?**<br>
   Экспериментальность и флаг `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`; отсутствие автоматической worktree-изоляции; permission mode lead у teammates; task list только при включённых Task tools (`CLAUDE_CODE_ENABLE_TODO_TOOLS=1`), иначе mailbox; возможное запаздывание статусов; `/resume` не восстанавливает in-process teammates.<br>
   → [Лекция 3](lecture3/index.html)

15. **Какие опасные обещания про agent team нужно заменить зрелыми формулировками?**<br>
   «Сама построит проект» → параллельно исследует части и вернёт материал человеку; «без review» → нужны evidence, diff и human decision; «сама сольёт конфликты» → ownership, merge order и human judgment; «для любой задачи» → только независимые workstreams с ясной проверкой; «чем больше, тем быстрее» → каждый участник увеличивает coordination cost.<br>
   → [Лекция 3](lecture3/index.html)

## Лекция 4 — orchestration patterns

16. **Почему паттерн оркестрации — это схема, а не набор агентов?**<br>
   Паттерн задаёт роли, артефакты и проверяемые границы: кто что делает, что отдаёт, как следующий понимает, что результат рабочий. Конкретная роль может исполняться plan mode, main session, fresh session, subagent или человеком; схема переживает смену версии Claude Code. Если не можете назвать первый артефакт паттерна — паттерна пока нет.<br>
   → [Лекция 4](lecture4/index.html)

17. **Как работает базовая тройка planner / executor / verifier?**<br>
   Planner фиксирует цель, границы, риски и проверки в `PLAN.md`; executor делает изменение и отдаёт diff + changed files; verifier независимо проверяет по agreed checks и возвращает `VERIFY.md` с `VERIFIED`, `REWORK` или `BLOCKED`. Затем решение принимает человек.<br>
   → [Лекция 4](lecture4/index.html)

18. **Когда нужен researcher / implementer / reviewer?**<br>
   Когда задача ещё не понятна и сначала нужно разобраться в системе. Researcher отдаёт `CODEBASE_NOTE.md` с фактами и рисками; implementer меняет код в узкой зоне; reviewer в fresh session проверяет diff и note, не превращаясь во второго researcher.<br>
   → [Лекция 4](lecture4/index.html)

19. **Почему роль не обязана быть отдельным агентом?**<br>
   Реализацию выбирают по риску и сложности, а не по симметрии. planner часто достаточно в plan mode, researcher — read-only subagent, executor — main session, reviewer/verifier — fresh session или read-only subagent, tester — отдельная сессия или человек. Лишний агент добавляет coordination cost.<br>
   → [Лекция 4](lecture4/index.html)

20. **Почему verifier называют центром схемы?**<br>
   Вокруг него формализуется finish line: конкретные tests, diff scope, неизменность контракта и вердикт `VERIFIED`/`REWORK`/`BLOCKED`. Без termination model executor улучшает результат бесконечно, а человек вручную спрашивает «теперь лучше?». Verifier переводит работу в проверяемое условие и human decision.<br>
   → [Лекция 4](lecture4/index.html)

## Лекция 5 — делегирование и границы

21. **По каким осям можно делить работу и какое правило выбора оси?**<br>
   Файлы, каталоги, модули, слои, пользовательские сценарии, артефакты и риск-зоны. Главная ось должна быть одна; иначе получается квест на внимательность. Один owner на файл или модуль, если возможно: двое на одном классе или DTO инвестируют в конфликт.<br>
   → [Лекция 5](lecture5/index.html)

22. **Какие пять частей обязательны в delegation brief?**<br>
   Scope — где можно работать; Preserve — что нельзя сломать; Don't touch — запретные зоны; Stop when — проверяемое условие остановки; Return — что передать дальше: changed files, test output, risk note/evidence.<br>
   → [Лекция 5](lecture5/index.html)

23. **Почему stop condition важнее энтузиазма и какой она должна быть?**<br>
   Без неё агент остановится по внутреннему чувству прекрасного. Условие должно быть проверяемым машиной или очень конкретным: зелёный test, diff только в согласованных файлах, неизменный API. Evidence — не украшение: без файлов, тестов и risk note проверять нечего.<br>
   → [Лекция 5](lecture5/index.html)

24. **Зачем придумывать порядок интеграции до старта?**<br>
   Чтобы merge conflicts и зависимости контрактов не выяснялись, когда агенты уже всё поменяли. Для orders filter: planner/contract → backend → frontend → verifier → human. Если два исполнителя меняют общий DTO, настоящей параллельности нет: контракт нужно заморозить или сериализовать работу.<br>
   → [Лекция 5](lecture5/index.html)

25. **Как выглядит failure path при падении одного worker?**<br>
   Timeout сохраняет готовые artifacts и останавливает ожидание; временная ошибка получает один bounded retry с backoff; важная ветка — replacement worker или fallback source; при достаточном coverage — partial join и отмена лишней ветки. Пробел остаётся видимым в artifact. Встроенный предохранитель — лимит subagents.<br>
   → [Лекция 5](lecture5/index.html)

## Прикладные сценарии

26. **Чем `/subtask` отличается от `/fork`?**<br>
   `/subtask <task>` — forked subagent с полным контекстом разговора; результат возвращается в текущую сессию. `/fork` — копия разговора в отдельную фоновую сессию, она появляется в `claude agents`. Это разные входы: один возвращает результат, другой создаёт независимую сессию.<br>
   → [Лекция 4](lecture4/index.html)

27. **Почему join — не сбор сообщений, а сборка общего результата?**<br>
   Локально верные ответы могут противоречить друг другу. Join приводит их к одной schema и stable ID, убирает дубли с сохранением provenance, отмечает `CONFLICT` с evidence обеих сторон и оставляет `partial coverage` вместо догадки. Verifier проверяет итоговый artifact после join.<br>
   → [Лекция 4](lecture4/index.html)

28. **Как agent view помогает против «зомби-сессий»?**<br>
   Показывает активные фоновые сессии, их owner, статус и pending decisions. `claude agents` даёт список, `Space` — peek/reply, `Enter` — подключение, `/list-agents` — кому можно писать. С момента второго workstream нужен явный способ видеть status, owner и решения, иначе сессии теряются.<br>
   → [Лекция 1](lecture1/index.html)

29. **Как практика вебинара предлагает оценивать пользу параллельности?**<br>
   Сначала сделать single-agent baseline с временем, token cost и ручной проверкой, затем parallel run. Сравнить полноту, ошибки, время, token cost и human review effort; verdict — `parallel helped`, `single-agent better` или `inconclusive` с evidence. Один A/B-запуск — сигнал, не доказательство.<br>
   → [Практика вебинара](../practice/index.html)

30. **Какие три пользовательских выхода у цикла и в чём ограничение `/goal`?**<br>
   `VERIFIED` — checks прошли, дальше человек; `REWORK` — failing check и ограниченная итерация; `BLOCKED` — нет данных или лимит, нужны evidence и вопрос. `/goal <condition>` лишь просит модель оценивать условие, но не запускает tests и не читает files; для детерминированной остановки нужен test script или command-based Stop hook.<br>
   → [Лекция 4](lecture4/index.html)

## Статус

- 30 вопросов покрывают все 5 лекций уровня 15 и практику вебинара.
- Вопросы синхронизированы с презентацией вебинара 11.
- Практика вебинара вынесена отдельно: [Research-workflow](../practice/index.html).
- Аудит покрытия: [COVERAGE.md](../COVERAGE.md).
- При изменении лекций этот файл нужно обновлять вместе с ними.

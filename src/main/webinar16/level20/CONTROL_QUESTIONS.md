# Уровень 20 — контрольные вопросы

Контрольный блок по 5 лекциям уровня 20: 30 открытых вопросов с короткими ответами и ссылками на конспекты. 25 базовых покрывают verification harness, behavior preservation, characterization, safe incremental loop и архитектурный refactoring, 5 прикладных — baseline/typecheck, golden master, падение теста, скрытую миграцию и финальное evidence.

## Лекция 1 — Verification harness: сенсоры

1. **Что в лекции называется verification harness?**<br>
   Набор локальных повторяемых проверок с быстрой обратной связью по ходу работы: formatter, linter, type-check, build, unit/integration tests, coverage, static analysis, security scan и code intelligence. Это приборная панель автора, а не quality gate.<br>
   → [Лекция 1](lecture1/index.html)
2. **Что такое deterministic sensor?**<br>
   Проверка, которая на одном и том же коде даёт один и тот же результат. Нестабильный тест, который то зелёный, то красный без изменений, — не датчик; «мне кажется, стало чище» — тоже не датчик.<br>
   → [Лекция 1](lecture1/index.html)
3. **Какой датчик harness работает до первого редактирования?**<br>
   Code intelligence: поиск ссылок, иерархия вызовов, навигация по символам и диагностика language server. Он помогает заранее увидеть usages, связанные тесты, публичные контракты и blast radius.<br>
   → [Лекция 1](lecture1/index.html)
4. **Чем локальный harness отличается от quality gate?**<br>
   Harness даёт быструю обратную связь автору во время работы, может быть частичным и точечным, используется до/во время/после изменений. Quality gate обязателен и фиксирован, работает на границе merge/release и решает, можно ли двигать изменение дальше.<br>
   → [Лекция 1](lecture1/index.html)
5. **Зачем снимать baseline до Edit и что делать, если проверка не запускалась?**<br>
   Baseline отделяет новый failure от старого шума и позволяет сравнивать delta. Pre-existing failures записывают отдельно. Если baseline или нужный signal отсутствует, verdict — INCONCLUSIVE, а не safe. При tests PASS и typecheck FAIL правильный ход — inspect.<br>
   → [Лекция 1](lecture1/index.html)

## Лекция 2 — Refactoring и behavior preservation

6. **Как лекция определяет refactoring?**<br>
   Structural change without behavior change: меняем внутреннюю структуру, но не внешний контракт. Внешний потребитель не должен заметить разницы; иначе это уже bugfix, feature, migration или rewrite.<br>
   → [Лекция 2](lecture2/index.html)
7. **Что относится к внешне наблюдаемому поведению, а что — к внутренней структуре?**<br>
   Наблюдаемое: HTTP-статус и JSON, публичный контракт/типы, записи в БД, события, текст ошибки клиенту, порядок побочных эффектов. Внутреннее: private helper, имена локальных переменных, разбиение метода, перестановка внутренних строк без изменения результата.<br>
   → [Лекция 2](lecture2/index.html)
8. **К какой категории относится «заодно исправил старый баг во время refactor»?**<br>
   К bugfix, а не к refactor: поведение изменилось. Исправление нужно вынести в отдельную задачу/PR с regression-тестом, чтобы refactor оставался behavior-preserving.<br>
   → [Лекция 2](lecture2/index.html)
9. **Почему контракт шире return value?**<br>
   Одинаковый return value не гарантирует сохранение public type, порядка side effects, числа внешних вызовов и operational signals. Деталь становится observable, когда у неё есть consumer: другие модули, API-клиенты, БД, очередь, поддержка.<br>
   → [Лекция 2](lecture2/index.html)
10. **Как формулируется узкий запрос к Claude на refactor-шаг?**<br>
   Сначала можно попросить только найти кандидатов и классифицировать их без изменений. Затем — один шаг с границами: не менять API, статусы, тексты и зависимости; не выходить за разрешённые файлы; при обнаружении bugfix opportunity остановиться и описать отдельно.<br>
   → [Лекция 2](lecture2/index.html)

## Лекция 3 — Lightweight characterization

11. **Что фиксирует lightweight characterization test?**<br>
   Что код делает сейчас в конкретном наблюдаемом сценарии, а не каким поведение должно быть. Обычно это 1–2 теста, зелёных на текущем коде до production Edit; они дают локальную страховку перед refactor.<br>
   → [Лекция 3](lecture3/index.html)
12. **Какие две фразы лекция рекомендует включать в запрос к Claude перед characterization?**<br>
   «Do not modify production code yet» — пока только фиксируем поведение; «Do not assume this behavior is correct» — characterization не объявляет текущее поведение правильным.<br>
   → [Лекция 3](lecture3/index.html)
13. **Что characterization-тест должен проверять, а что фиксировать не стоит?**<br>
   Проверять: статус результата, код причины, сообщение, наблюдаемый побочный эффект, внешний ответ. Не фиксировать: имя private helper, локальную переменную, число вызовов внутреннего метода, порядок мелких шагов реализации.<br>
   → [Лекция 3](lecture3/index.html)
14. **Что такое golden master и как поступать с подозрительным значением?**<br>
   Golden master сохраняет текущее поведение, включая странности, но не доказывает правильность. Подозрительное значение вроде feeCents: 12900 помечают uncertainty и не исправляют внутри refactor; подтверждённый defect получает отдельный bugfix с regression-тестом.<br>
   → [Лекция 3](lecture3/index.html)
15. **Где lightweight characterization перестаёт работать?**<br>
   Когда задача шире одного метода/узкого flow: большой модуль с интеграциями и побочными эффектами, несколько пакетов, изменение внешнего контракта или желание заодно поменять бизнес-правило. Тогда нужно сузить refactor или строить более глубокую safety net.<br>
   → [Лекция 3](lecture3/index.html)

## Лекция 4 — Safe incremental refactoring loop

16. **Из каких шагов состоит safe incremental refactoring loop?**<br>
   Маленькая цель → safety net → минимальное изменение → точечная проверка → просмотр diff → один commit. Затем вопрос: нужен ли ещё шаг; если нет — стоп.<br>
   → [Лекция 4](lecture4/index.html)
17. **Чем заканчивается один шаг цикла и почему?**<br>
   Одним commit. Это граница смысла: одна трансформация, которую можно отдельно понять и откатить. После commit шаг заканчивается; следующий начинается с нового маленького плана.<br>
   → [Лекция 4](lecture4/index.html)
18. **Какая реакция по умолчанию, если после refactor существующий тест упал?**<br>
   Остановиться и разобраться, не меняя и не ослабляя тест. Проверить, не изменилось ли поведение; при необходимости откатить шаг. Refactor проходит на старых тестах; вторая неудачная попытка или непонятный diff — сигнал к rollback и диагностике.<br>
   → [Лекция 4](lecture4/index.html)
19. **Чем отличаются три green-кейса A/B/C?**<br>
   A — тесты и typecheck зелёные, изменены 2 файла, helper извлечён без изменения public type → commit. B — checks зелёные, но 9 файлов, переименованы DTO → reject из-за scope. C — tests PASS, typecheck не запускался → INCONCLUSIVE: отсутствующий signal не зелёный.<br>
   → [Лекция 4](lecture4/index.html)
20. **Какие hooks и проверки рекомендуются в safe loop?**<br>
   PostToolUse с matcher Edit|Write для formatter/lint; Stop hook для typecheck, чтобы Claude не завершил ход с красным typecheck. Полный suite может быть слишком медленным для каждого Edit; после последнего шага запускаются broader relevant checks.<br>
   → [Лекция 4](lecture4/index.html)

## Лекция 5 — Архитектурный refactoring и приёмка PR

21. **Остаётся ли архитектурный refactor refactoring?**<br>
   Да, пока не меняется наблюдаемое поведение. Вынос публикации события в OrderEventPublisher — refactor; изменение REST-ответа, topic, payload, зависимости или бизнес-правила — уже не refactor.<br>
   → [Лекция 5](lecture5/index.html)
22. **Почему OrderService «знает слишком много» и как это исправить?**<br>
   Он одновременно держит бизнес-правило, сохранение в репозиторий и отправку события в Kafka. Публикацию выносят в OrderEventPublisher, сохраняя тот же topic, payload и вызов completeOrderFinalization; бизнес-сервис перестаёт знать про Kafka напрямую.<br>
   → [Лекция 5](lecture5/index.html)
23. **Когда полезен интерфейс OrderEvents и что проверяет unit-тест?**<br>
   Интерфейс полезен, когда делает границу бизнес-логики и инфраструктуры яснее; вводить его всюду ради религии не нужно. Unit-тест проверяет, что OrderService делегирует событие границе OrderEvents, а integration test — что внешний flow и контракт сохранены.<br>
   → [Лекция 5](lecture5/index.html)
24. **Почему скрытая миграция внутри refactor PR опасна?**<br>
   Она ломает обещание behavior preserved: под видом уборки меняются зависимости, конфиг, сериализация, topic или API. Reviewer оценивает PR как безопасный cleanup, а риск и сложность отката растут. Такие изменения выносят в отдельные задачи.<br>
   → [Лекция 5](lecture5/index.html)
25. **Что должно быть в критериях приёмки и финальном evidence refactor PR?**<br>
   Критерии: внешнее поведение сохранено, public type/проверки зелёные, diff понятен, сложность ниже, зависимостей и скрытой миграции нет, откат дешёвый. Финальная карточка: structural goal, preserved behavior, not proven, evidence и decision; verdicts — BEHAVIOR_PRESERVED / BEHAVIOR_CHANGED / INCONCLUSIVE.<br>
   → [Лекция 5](lecture5/index.html)

## Прикладные сценарии

26. **Tests возвращают 12 passed, а typecheck падает с TS2339. Что делать?**<br>
   Не считать изменение safe: оба сигнала правдивы, typecheck поймал нарушение public type. Выбрать inspect — найти, почему structural step изменил public type; не продолжать continue поверх неизвестного diff. Rollback допустим, если scope уже потерян.<br>
   → [Лекция 1](lecture1/index.html)
27. **Characterization зафиксировал feeCents: 12900, хотя product owner ожидал 11900. Что делать?**<br>
   Пометить значение как uncertainty в CHARACTERIZATION.md и не исправлять внутри refactor. Если дефект подтверждён — отдельная bugfix-задача с regression-тестом. Golden master сохраняет текущее поведение, но не доказывает его правильность.<br>
   → [Лекция 3](lecture3/index.html)
28. **После refactor упал существующий тест, и агент предлагает подправить ожидание, чтобы стало зелёным. Что делать?**<br>
   Отклонить правку теста: рефакторинг должен сохранять поведение. Остановиться, разобраться, не изменилось ли поведение; при необходимости откатить шаг. Ослабление assert — скользкая дорожка.<br>
   → [Лекция 4](lecture4/index.html)
29. **В refactor PR вместе с выносом publisher поменяли topic события и обновили spring-kafka. Все checks зелёные. Что делать?**<br>
   Это reject/разделение задач: изменение topic — внешний контракт, обновление зависимости — migration. Такой PR нарушает behavior preserved и содержит скрытую миграцию; вынести изменения в отдельные PR, оставить только behavior-preserving шаг.<br>
   → [Лекция 5](lecture5/index.html)
30. **Можно ли написать в финальном отчёте «safe refactor» без других деталей?**<br>
   Нет. Нужна ограниченная карточка: structural goal, preserved behavior, NOT PROVEN, baseline/after evidence, diff/map и decision. «Safe» — не свойство ответа Claude, а утверждение в пределах доказанного claim; при отсутствии signal verdict — INCONCLUSIVE.<br>
   → [Лекция 5](lecture5/index.html)

## Статус

- 30 вопросов покрывают все 5 лекций уровня 20 и практику DeliveryQuoteService.
- Вопросы синхронизированы с презентацией вебинара 16.
- Практика вебинара: [DeliveryQuoteService](../practice/index.html).
- Аудит покрытия: [COVERAGE.md](../COVERAGE.md).
- При изменении лекций этот файл нужно обновлять вместе с ними.

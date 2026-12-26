# Структура конспектов Claude Code

Этот файл фиксирует структуру, по которой мы ведём конспекты. Его нужно обновлять при добавлении новых вебинаров, уровней и лекций.

## Короткая формула

`webinarN/levelN/lectureN` → `summary.txt` + `index.html` → в конце практика на 15–25 минут → практики вебинара отдельно → контрольные вопросы отдельно.

## Базовая структура

```text
src/main/
  index.html          # главная страница сайта
  webinar1/
    README.md
    CONTROL_QUESTIONS.md
    CONTROL_QUESTIONS.html
    level1/
      README.md
      lecture1/
        summary.txt
        index.html
      ...
    level2/
      README.md
      lecture1/
      ...
    practice/
      index.html
      summary.txt
  webinar2/
    README.md
    level3/
      README.md
      CONTROL_QUESTIONS.md
      CONTROL_QUESTIONS.html
      lecture1/
      ...
    level4/
      README.md
      CONTROL_QUESTIONS.md
      CONTROL_QUESTIONS.html
      lecture1/
      lecture2/
      lecture3/
      lecture4/
      lecture5/
    practice/
      index.html
      1-calculator/
        summary.txt
        index.html
      2-simulations/
        summary.txt
        index.html
  webinar3/
    README.md
    COVERAGE.md
    level5/
      README.md
      CONTROL_QUESTIONS.md
      CONTROL_QUESTIONS.html
      lecture1/
        summary.txt
        index.html
      lecture2/
        summary.txt
        index.html
      lecture3/
        summary.txt
        index.html
      lecture4/
        summary.txt
        index.html
      lecture5/
        summary.txt
        index.html
    level6/
      README.md
      CONTROL_QUESTIONS.md
      CONTROL_QUESTIONS.html
      lecture1/
        summary.txt
        index.html
      lecture2/
        summary.txt
        index.html
      lecture3/
        summary.txt
        index.html
      lecture4/
        summary.txt
        index.html
      lecture5/
        summary.txt
        index.html
    practice/
      summary.txt
      index.html
      locales.json
  webinar4/
    README.md
    COVERAGE.md
    level7/
      README.md
      CONTROL_QUESTIONS.md
      CONTROL_QUESTIONS.html
      lecture1/
        summary.txt
        index.html
      lecture2/
        summary.txt
        index.html
      lecture3/
        summary.txt
        index.html
      lecture4/
        summary.txt
        index.html
      lecture5/
        summary.txt
        index.html
    level8/
      README.md
      CONTROL_QUESTIONS.md
      CONTROL_QUESTIONS.html
      lecture1/
        summary.txt
        index.html
      lecture2/
        summary.txt
        index.html
      lecture3/
        summary.txt
        index.html
      lecture4/
        summary.txt
        index.html
      lecture5/
        summary.txt
        index.html
    practice/
      summary.txt
      index.html
      haiku-50-starter.zip
      starter/
        index.html
        server.js
        ...
  webinar5/
    README.md
    COVERAGE.md
    level9/
      README.md
      CONTROL_QUESTIONS.md
      CONTROL_QUESTIONS.html
      lecture1/
        summary.txt
        index.html
      lecture2/
        summary.txt
        index.html
      lecture3/
        summary.txt
        index.html
      lecture4/
        summary.txt
        index.html
      lecture5/
        summary.txt
        index.html
    practice/
      summary.txt
      index.html
  webinar6/
    README.md
    COVERAGE.md
    level10/
      README.md
      CONTROL_QUESTIONS.md
      CONTROL_QUESTIONS.html
      lecture1/
        summary.txt
        index.html
      lecture2/
        summary.txt
        index.html
      lecture3/
        summary.txt
        index.html
      lecture4/
        summary.txt
        index.html
      lecture5/
        summary.txt
        index.html
    practice/
      summary.txt
      index.html
  webinar7/
    README.md
    COVERAGE.md
    level11/
      README.md
      CONTROL_QUESTIONS.md
      CONTROL_QUESTIONS.html
      lecture1/
        summary.txt
        index.html
      lecture2/
        summary.txt
        index.html
      lecture3/
        summary.txt
        index.html
      lecture4/
        summary.txt
        index.html
      lecture5/
        summary.txt
        index.html
    practice/
      summary.txt
      index.html
  webinar8/
    README.md
    COVERAGE.md
    level12/
      README.md
      CONTROL_QUESTIONS.md
      CONTROL_QUESTIONS.html
      lecture1/
        summary.txt
        index.html
      lecture2/
        summary.txt
        index.html
      lecture3/
        summary.txt
        index.html
      lecture4/
        summary.txt
        index.html
      lecture5/
        summary.txt
        index.html
    practice/
      summary.txt
      index.html
  webinar9/
    README.md
    COVERAGE.md
    level13/
      README.md
      CONTROL_QUESTIONS.md
      CONTROL_QUESTIONS.html
      lecture1/
        summary.txt
        index.html
      lecture2/
        summary.txt
        index.html
      lecture3/
        summary.txt
        index.html
      lecture4/
        summary.txt
        index.html
      lecture5/
        summary.txt
        index.html
    practice/
      summary.txt
      index.html
  webinar10/
    README.md
    COVERAGE.md
    level14/
      README.md
      CONTROL_QUESTIONS.md
      CONTROL_QUESTIONS.html
      lecture1/
        summary.txt
        index.html
      lecture2/
        summary.txt
        index.html
      lecture3/
        summary.txt
        index.html
      lecture4/
        summary.txt
        index.html
      lecture5/
        summary.txt
        index.html
    practice/
      summary.txt
      index.html
  webinar11/
    README.md
    COVERAGE.md
    level15/
      README.md
      CONTROL_QUESTIONS.md
      CONTROL_QUESTIONS.html
      lecture1/
        summary.txt
        index.html
      lecture2/
        summary.txt
        index.html
      lecture3/
        summary.txt
        index.html
      lecture4/
        summary.txt
        index.html
      lecture5/
        summary.txt
        index.html
    practice/
      summary.txt
      index.html
  webinar12/
    README.md
    COVERAGE.md
    level16/
      README.md
      CONTROL_QUESTIONS.md
      CONTROL_QUESTIONS.html
      lecture1/
        summary.txt
        index.html
      lecture2/
        summary.txt
        index.html
      lecture3/
        summary.txt
        index.html
      lecture4/
        summary.txt
        index.html
      lecture5/
        summary.txt
        index.html
    practice/
      summary.txt
      index.html
  webinar13/
    README.md
    COVERAGE.md
    level17/
      README.md
      CONTROL_QUESTIONS.md
      CONTROL_QUESTIONS.html
      lecture1/
        summary.txt
        index.html
      lecture2/
        summary.txt
        index.html
      lecture3/
        summary.txt
        index.html
      lecture4/
        summary.txt
        index.html
      lecture5/
        summary.txt
        index.html
    practice/
      summary.txt
      index.html
  webinar14/
    README.md
    COVERAGE.md
    level18/
      README.md
      CONTROL_QUESTIONS.md
      CONTROL_QUESTIONS.html
      lecture1/
        summary.txt
        index.html
      lecture2/
        summary.txt
        index.html
      lecture3/
        summary.txt
        index.html
      lecture4/
        summary.txt
        index.html
      lecture5/
        summary.txt
        index.html
    practice/
      summary.txt
      index.html
  webinar15/
    README.md
    COVERAGE.md
    level19/
      README.md
      CONTROL_QUESTIONS.md
      CONTROL_QUESTIONS.html
      lecture1/
        summary.txt
        index.html
      lecture2/
        summary.txt
        index.html
      lecture3/
        summary.txt
        index.html
      lecture4/
        summary.txt
        index.html
      lecture5/
        summary.txt
        index.html
    practice/
      summary.txt
      index.html
  webinar16/
    README.md
    COVERAGE.md
    level20/
      README.md
      CONTROL_QUESTIONS.md
      CONTROL_QUESTIONS.html
      lecture1/
        summary.txt
        index.html
      lecture2/
        summary.txt
        index.html
      lecture3/
        summary.txt
        index.html
      lecture4/
        summary.txt
        index.html
      lecture5/
        summary.txt
        index.html
    practice/
      summary.txt
      index.html
  webinar17/
    README.md
    COVERAGE.md
    level21/
      README.md
      CONTROL_QUESTIONS.md
      CONTROL_QUESTIONS.html
      lecture1/
        summary.txt
        index.html
      lecture2/
        summary.txt
        index.html
      lecture3/
        summary.txt
        index.html
      lecture4/
        summary.txt
        index.html
      lecture5/
        summary.txt
        index.html
    practice/
      summary.txt
      index.html
  webinar18/
    README.md
    COVERAGE.md
    level22/
      README.md
      CONTROL_QUESTIONS.md
      CONTROL_QUESTIONS.html
      lecture1/
        summary.txt
        index.html
      lecture2/
        summary.txt
        index.html
      lecture3/
        summary.txt
        index.html
      lecture4/
        summary.txt
        index.html
      lecture5/
        summary.txt
        index.html
    practice/
      summary.txt
      index.html
```

## Правила

- Каждая лекция живёт в папке `webinarN/levelN/lectureN/`.
- У каждой лекции обязательно есть два синхронизированных файла: `summary.txt` и `index.html`.
- Локальная папка `lecture1` соответствует первой лекции уровня. В URL курса JavaRush она может называться `lecture01` (zero-padding), но в файловой структуре используем `lecture1`.
- В конце каждой лекции, обычно после раздела «Что запомнить» и перед футером, должна быть практика по этой лекции.
- Практика оформляется в обоих файлах:
  - в `summary.txt` — заголовок `## Практика (15–25 минут)`;
  - в `index.html` — секция `<section><h2>Практика (15–25 минут)</h2>...</section>`.
- Практика должна быть короткой: 15–25 минут, конкретные шаги, команды или промпты, критерии самопроверки.
- Для Git, permissions, секретов и других потенциально опасных действий используем только учебный scratch-проект и фейковые данные.
- Полное эталонное решение в лекцию не добавляем: практика должна оставаться практикой.
- Практики вебинара — отдельные capstone-задания в `webinarN/practice/`. Они не заменяют практику в конце каждой лекции и не дублируются в лекциях.
- Контрольные вопросы живут отдельно и выровнены по единому объёму: `webinar1/CONTROL_QUESTIONS.md` содержит 60 вопросов по уровням 1–2 (по 30 на уровень), а каждый уровень 3–22 имеет свой `levelN/CONTROL_QUESTIONS.md` на 30 вопросов — 25 базовых и 5 прикладных. Рядом с каждым `.md` лежит синхронизированный `.html`.

## Шаблон практики

```text
## Практика (15–25 минут)

**Цель:** ...

**Что сделать:**
1. ...
2. ...
3. ...

**Проверка:**
- ...
- ...
```

HTML-аналог:

```html
<section>
  <h2>Практика (15–25 минут)</h2>
  <p><strong>Цель:</strong> ...</p>
  <h3>Что сделать</h3>
  <ol>
    <li>...</li>
  </ol>
  <h3>Проверка</h3>
  <ul>
    <li>...</li>
  </ul>
</section>
```

## Текущее наполнение

- **Вебинар 1:** уровни 1–2, 10 лекций, практика вебинара, 60 контрольных вопросов (по 30 на уровень). Аудит покрытия: [вебинар 1](webinar1/COVERAGE.md).
- **Вебинар 2:** уровень 3 — 5 лекций, уровень 4 — 5 лекций, практики `1-calculator` и `2-simulations`, по 30 контрольных вопросов на уровень 3 и уровень 4. Аудит покрытия: [вебинар 2](webinar2/COVERAGE.md).
- **Вебинар 3:** уровень 5 — 5 лекций (operational model, context selection, context budget, context pollution, session lifecycle) и 30 вопросов; уровень 6 — 5 лекций (длинные задачи, checkpoints/rewind, Git-first recovery, worktree, handoff и fresh reviewer) и 30 вопросов; практика — справочник локалей. Аудит покрытия: [вебинар 3](webinar3/COVERAGE.md).
- **Вебинар 4:** уровень 7 — лекции 1–5 (discovery, evidence-based Q&amp;A, `CODEBASE_INVENTORY.md`, dependency map, runtime flow и точки входа), 30 контрольных вопросов; уровень 8 — лекции 1–5 (карта API и интеграций; IDE, терминал и логи; subagents; AI-assisted documentation; docs-as-code review), 30 контрольных вопросов; практика — Haiku 50 (аудит чужого проекта и генератор хайку). Аудит покрытия: [вебинар 4](webinar4/COVERAGE.md).
- **Вебинар 5:** уровень 9 — лекции 1–5 (extension taxonomy; slash-команды; переход от prompt к skill; `SKILL.md`, метаданные и права; dynamic context и supporting files), 30 контрольных вопросов; практика — `/prompt-improve`. Аудит покрытия: [вебинар 5](webinar5/COVERAGE.md).
- **Вебинар 6:** уровень 10 — лекции 1–5 (plugin как упаковка workflow; выбор по категориям; scope, namespace и lifecycle; проверка plugin; team-ready prototype), 30 контрольных вопросов; практика — team-kit и проверка plugin. Аудит покрытия: [вебинар 6](webinar6/COVERAGE.md).
- **Вебинар 7:** уровень 11 — лекции 1–5 (терминология агентов; built-in delegation; custom subagent; engineering contract; роли агентов и 3-слойная модель review), 30 контрольных вопросов; практика — md2html. Аудит покрытия: [вебинар 7](webinar7/COVERAGE.md).
- **Вебинар 8:** уровень 12 — лекции 1–5 (tools и permissions; scoped skills/MCP/memory; context и worktree isolation; output contract; lifecycle и evaluation), 30 контрольных вопросов; практика — file2md. Аудит покрытия: [вебинар 8](webinar8/COVERAGE.md).
- **Вебинар 9:** уровень 13 — лекции 1–5 (MCP как внешний слой; правило «сначала вручную»; категории возможностей; конфиг MCP; четыре зоны риска), 30 контрольных вопросов; практика — MCP-витрина. Аудит покрытия: [вебинар 9](webinar9/COVERAGE.md).
- **Вебинар 10:** уровень 14 — лекции 1–5 (tool capability preflight; шесть сценариев tool integration; hooks event/matcher/handler; лестница раскатки и session hooks; debugging, side effects и recovery), 30 контрольных вопросов; практика — три хука на три группы; презентация синхронизирована. Аудит покрытия: [вебинар 10](webinar10/COVERAGE.md).
- **Вебинар 11:** уровень 15 — лекции 1–5 (уровни параллельности; fitness check; agent teams; orchestration patterns; делегирование, brief и границы ответственности), 30 контрольных вопросов; практика — research-workflow; презентация синхронизирована. Аудит покрытия: [вебинар 11](webinar11/COVERAGE.md).
- **Вебинар 12:** уровень 16 — лекции 1–5 (worktree workstreams; agent pipeline на артефактах; конфликты и merge; 3-layer review; метрики пользы AI-workflow), 30 контрольных вопросов; практика — контент-фабрика; презентация синхронизирована. Аудит покрытия: [вебинар 12](webinar12/COVERAGE.md).
- **Вебинар 13:** уровень 17 — лекции 1–5 (issue-to-PR workflow; Issue Intake Note; plan-mode investigation; Implementation Plan; PR slices и reviewable implementation path), 30 контрольных вопросов; практика — issue-to-PR; презентация синхронизирована. Аудит покрытия: [вебинар 13](webinar13/COVERAGE.md).
- **Вебинар 14:** уровень 18 — лекции 1–5 (controlled implementation loop; debugging и root cause analysis; bug fixing и regression evidence; commit discipline и PR packaging; diff-based verification и L1 review: self-review, Claude-assisted, fresh-context, REVIEW_NOTES.md и human decision); отдельная практика «три diff» — принять, отклонить и повторить или остановиться; 30 контрольных вопросов (25 базовых и 5 прикладных); презентация синхронизирована, аудит покрытия: [вебинар 14](webinar14/COVERAGE.md).
- **Вебинар 15:** уровень 19 — лекции 1–5 (test strategy и risk-based testing; TDD loop; unit/integration/API; E2E/smoke/regression; test data, edge cases и quality review); практика ShelfWise pipeline; 30 контрольных вопросов (25 базовых и 5 прикладных); презентация синхронизирована, аудит покрытия: [вебинар 15](webinar15/COVERAGE.md).
- **Вебинар 16:** уровень 20 — лекции 1–5 (verification harness/сенсоры; behavior preservation; lightweight characterization; safe incremental loop; архитектурный refactoring и приёмка PR); практика DeliveryQuoteService; 30 контрольных вопросов (25 базовых и 5 прикладных); презентация синхронизирована, аудит покрытия: [вебинар 16](webinar16/COVERAGE.md).
- **Вебинар 17:** уровень 21 — лекция 1 (Claude Code в non-interactive mode: три точки участия в delivery, bounded run, structured output, permissions, границы применимости и advisory-роль AI-diagnosis); лекция 2 (Environment diagnostics: воспроизводимый setup, evidence, EVIDENCE_LOG.md, diagnostic request, три источника правды и config contract clean runner); лекция 3 (GitHub Actions: переносимая схема CI, workflow, PR-check, gate и advisory, trust boundary verify/diagnose, failure path, bounded Claude run без checkout, artifacts/redaction/provenance); лекция 4 (Build и packaging automation: контракт упаковки, multi-stage Dockerfile, smoke-check, README, EVIDENCE_LOG.md, artifact identity, proposal vs evidence и граница release); лекция 5 (Тесты в CI и разбор падений: CI verification, классификация, diagnostic request, targeted rerun, controlled fix, diagnosis schema и untrusted data); практика PulseDesk (delivery contract, CI gate и AI-diagnosis без checkout); 30 контрольных вопросов (25 базовых и 5 прикладных); [презентация вебинара 17](https://ru-claude-code-17-c3a8.javarush-university.workers.dev/) синхронизирована, аудит покрытия: [вебинар 17](webinar17/COVERAGE.md).
- **Вебинар 18:** уровень 22 — лекция 1 (Quality gate как граница решения: harness vs gate, Layer 2 review, deterministic checks, advisory AI-assisted review, must-pass/informational, explainable gate, `QUALITY_GATES.md`); лекция 2 (Документация как docs-as-code артефакт: delivery artifacts, сверка с кодом/командами/поведением, роль Claude-редактора, docs в PR и gate); лекция 3 (Release automation и граница действий: артефакт vs действие, semver/changelog/tag, release candidate в `QUALITY_GATES.md`, rollback note); лекция 4 (Скрипт, skill, MCP или plugin: лестница минимально достаточного инструмента, supporting helper, release-notes skill, разделение MCP/plugin и tool-readiness checklist); лекция 5 (Automation failure recovery: failure path, owner/logs/rerun/rollback/disable, triage, postmortem и automation maturity as system); практика TeamOrbit; 30 контрольных вопросов (25 базовых и 5 прикладных) (delivery contract, quality gates, docs drift, release skill, manifest/integrity, идемпотентный publish и recovery); [презентация вебинара 18](https://ru-claude-code-18-e816.javarush-university.workers.dev/) синхронизирована, аудит покрытия: [вебинар 18](webinar18/COVERAGE.md).
- **Публикация:** главная страница сайта — `src/main/index.html`; сайт публикуется через GitHub Pages (`.github/workflows/pages.yml`).

## Добавление новой лекции

1. Создать `webinarN/levelN/lectureN/`.
2. Добавить `summary.txt` и `index.html` в едином стиле.
3. В конце обоих файлов добавить практику по шаблону.
4. Обновить `README.md` соответствующего вебинара и `levelN/README.md`, если он есть.
5. Проверить HTML-валидность и ссылки.

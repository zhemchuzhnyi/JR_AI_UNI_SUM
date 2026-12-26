# JR_AI_UNI_SUM

Учебные конспекты курса **Claude Code** от JavaRush: вебинары → уровни → лекции.

Для каждой лекции есть текстовый конспект `summary.txt` и HTML-версия `index.html`. В конце каждой лекции — короткая практика на 15–25 минут. Отдельно лежат практики вебинаров и контрольные вопросы по уровням.

**Сайт:** https://zhemchuzhnyi.github.io/JR_AI_UNI_SUM/

## Что внутри

- **Вебинар 1** — уровни 1–2, 10 лекций, практика вебинара, 60 контрольных вопросов (по 30 на уровень).
- **Вебинар 2** — уровень 3 (5 лекций), уровень 4 (5 лекций), практики «калькулятор» и «симуляции», по 30 контрольных вопросов на уровень 3 и уровень 4.
- **Вебинар 3** — уровень 5, лекции 1–5: operational model, context selection, context budget, context pollution, session lifecycle; 30 контрольных вопросов. Уровень 6 — лекции 1–5: длинные задачи, checkpoints/rewind, Git-first recovery, worktree, handoff и fresh reviewer; 30 контрольных вопросов. Практика вебинара — справочник локалей.
- **Вебинар 4** — уровень 7, лекции 1–5: discovery, evidence-based Q&A, `CODEBASE_INVENTORY.md`, dependency map и runtime flow; уровень 8, лекции 1–5: API_MAP, runtime evidence, subagents, AI-assisted documentation и docs-as-code review; отдельная практика «Haiku 50»; по 30 контрольных вопросов на уровень 7 и уровень 8.
- **Вебинар 5** — уровень 9, лекции 1–5: extension taxonomy; slash-команды; переход от prompt к skill; `SKILL.md`, метаданные и права; dynamic context и supporting files; практика `/prompt-improve`; 30 контрольных вопросов.
- **Вебинар 6** — уровень 10, лекции 1–5: от skill к plugin, namespace, marketplace, install scopes, manifest, выбор по категориям, lifecycle, проверка и team-ready prototype; практика team-kit и 30 контрольных вопросов.
- **Вебинар 7** — уровень 11, лекции 1–5: терминология агентов, built-in delegation, кастомный subagent, engineering contract, роли агентов и 3-слойная модель review; практика md2html и 30 контрольных вопросов.
- **Вебинар 8** — уровень 12, лекции 1–5: tools и permissions, scoped skills/MCP/memory, context и worktree isolation, output contract, lifecycle и evaluation; практика file2md и 30 контрольных вопросов.
- **Вебинар 9** — уровень 13, лекции 1–5: MCP как внешний слой, правило «сначала вручную», категории возможностей, конфиг MCP и четыре зоны риска; практика MCP-витрины и 30 контрольных вопросов.
- **Вебинар 10** — уровень 14, лекции 1–5: tool capability preflight, шесть сценариев tool integration, hooks event/matcher/handler, лестница раскатки и debugging/recovery; практика «Три хука на три группы», 30 контрольных вопросов, презентация синхронизирована.
- **Вебинар 11** — уровень 15, лекции 1–5: уровни параллельности, fitness check, agent teams, orchestration patterns, делегирование и границы ответственности; практика research-workflow, 30 контрольных вопросов, презентация синхронизирована.
- **Вебинар 12** — уровень 16, лекции 1–5: worktree workstreams, agent pipeline на артефактах, конфликты и merge, 3-layer review, human checkpoints и метрики пользы; практика контент-фабрики, 30 контрольных вопросов, презентация синхронизирована.
- **Вебинар 13** — уровень 17, лекции 1–5: issue-to-PR workflow, intake, plan-mode investigation, Implementation Plan, PR slices и reviewable implementation path; практика issue-to-PR, 30 контрольных вопросов, презентация синхронизирована.
- **Вебинар 14** — уровень 18, лекции 1–5: controlled implementation loop, debugging/root cause analysis, bug fixing с regression evidence, commit/PR packaging и diff-based verification с L1 review; отдельная практика «три diff», 30 контрольных вопросов; презентация синхронизирована, аудит покрытия: [вебинар 14](src/main/webinar14/COVERAGE.md).
- **Вебинар 15** — уровень 19, лекции 1–5: test strategy/risk-based testing, TDD loop, unit/integration/API, E2E/smoke/regression и test data/quality review; практика ShelfWise pipeline, 30 контрольных вопросов; презентация синхронизирована, аудит покрытия: [вебинар 15](src/main/webinar15/COVERAGE.md).
- **Вебинар 16** — уровень 20, лекции 1–5: verification harness, behavior preservation, characterization, safe incremental loop и архитектурный refactoring/приёмка PR; практика DeliveryQuoteService, 30 контрольных вопросов; презентация синхронизирована, аудит покрытия: [вебинар 16](src/main/webinar16/COVERAGE.md).
- **Вебинар 17** — уровень 21, лекции 1–5: Claude Code в non-interactive mode, Environment diagnostics, GitHub Actions как переносимая схема CI, Build/packaging automation и Тесты в CI с разбором падений; практика PulseDesk (delivery contract, CI gate и AI-diagnosis без checkout), 30 контрольных вопросов; [презентация вебинара 17](https://ru-claude-code-17-c3a8.javarush-university.workers.dev/) синхронизирована, аудит покрытия: [вебинар 17](src/main/webinar17/COVERAGE.md).
- **Вебинар 18** — уровень 22, лекции 1–5: Quality gate как граница решения, Документация как docs-as-code артефакт, Release automation, выбор инструмента (скрипт, skill, MCP или plugin) и Automation failure recovery; практика TeamOrbit; 30 контрольных вопросов; [презентация вебинара 18](https://ru-claude-code-18-e816.javarush-university.workers.dev/) синхронизирована, аудит покрытия: [вебинар 18](src/main/webinar18/COVERAGE.md).

## Навигация

- [Вебинар 1](src/main/webinar1/README.md)
- [Вебинар 2](src/main/webinar2/README.md)
- [Вебинар 3](src/main/webinar3/README.md)
- [Вебинар 4](src/main/webinar4/README.md)
- [Вебинар 5](src/main/webinar5/README.md)
- [Вебинар 6](src/main/webinar6/README.md)
- [Вебинар 7](src/main/webinar7/README.md)
- [Вебинар 8](src/main/webinar8/README.md)
- [Вебинар 9](src/main/webinar9/README.md)
- [Вебинар 10](src/main/webinar10/README.md)
- [Вебинар 11](src/main/webinar11/README.md)
- [Вебинар 12](src/main/webinar12/README.md)
- [Вебинар 13](src/main/webinar13/README.md)
- [Вебинар 14](src/main/webinar14/README.md)
- [Вебинар 15](src/main/webinar15/README.md)
- [Вебинар 16](src/main/webinar16/README.md)
- [Вебинар 17](src/main/webinar17/README.md)
- [Вебинар 18](src/main/webinar18/README.md)

## Практики

- В конце каждой лекции — короткое упражнение с целью, шагами и самопроверкой.
- Для Git, permissions и работы с секретами используются только учебные репозитории и фейковые данные.
- Практики вебинаров — отдельные capstone-задания, они не заменяют практику в конце лекции.

## Контрольные вопросы

- [Вебинар 1 — 60 вопросов (по 30 на уровни 1–2)](src/main/webinar1/CONTROL_QUESTIONS.md)
- [Вебинар 2, уровень 3 — 30 вопросов](src/main/webinar2/level3/CONTROL_QUESTIONS.md)
- [Вебинар 2, уровень 4 — 30 вопросов](src/main/webinar2/level4/CONTROL_QUESTIONS.md)
- [Вебинар 3, уровень 5 — 30 вопросов](src/main/webinar3/level5/CONTROL_QUESTIONS.md)
- [Вебинар 3, уровень 6 — 30 вопросов](src/main/webinar3/level6/CONTROL_QUESTIONS.md)
- [Вебинар 4, уровень 7 — 30 вопросов](src/main/webinar4/level7/CONTROL_QUESTIONS.md)
- [Вебинар 4, уровень 8 — 30 вопросов](src/main/webinar4/level8/CONTROL_QUESTIONS.md)
- [Вебинар 5, уровень 9 — 30 вопросов](src/main/webinar5/level9/CONTROL_QUESTIONS.md)
- [Вебинар 6, уровень 10 — 30 вопросов](src/main/webinar6/level10/CONTROL_QUESTIONS.md)
- [Вебинар 7, уровень 11 — 30 вопросов](src/main/webinar7/level11/CONTROL_QUESTIONS.md)
- [Вебинар 8, уровень 12 — 30 вопросов](src/main/webinar8/level12/CONTROL_QUESTIONS.md)
- [Вебинар 9, уровень 13 — 30 вопросов](src/main/webinar9/level13/CONTROL_QUESTIONS.md)
- [Вебинар 10, уровень 14 — 30 вопросов](src/main/webinar10/level14/CONTROL_QUESTIONS.md)
- [Вебинар 11, уровень 15 — 30 вопросов](src/main/webinar11/level15/CONTROL_QUESTIONS.md)
- [Вебинар 12, уровень 16 — 30 вопросов](src/main/webinar12/level16/CONTROL_QUESTIONS.md)
- [Вебинар 13, уровень 17 — 30 вопросов](src/main/webinar13/level17/CONTROL_QUESTIONS.md)
- [Вебинар 14, уровень 18 — 30 вопросов](src/main/webinar14/level18/CONTROL_QUESTIONS.md)
- [Вебинар 15, уровень 19 — 30 вопросов](src/main/webinar15/level19/CONTROL_QUESTIONS.md)
- [Вебинар 16, уровень 20 — 30 вопросов](src/main/webinar16/level20/CONTROL_QUESTIONS.md)
- [Вебинар 17, уровень 21 — 30 вопросов](src/main/webinar17/level21/CONTROL_QUESTIONS.md)
- [Вебинар 18, уровень 22 — 30 вопросов](src/main/webinar18/level22/CONTROL_QUESTIONS.md)

# Вебинар 17

**Презентация:** https://ru-claude-code-17-c3a8.javarush-university.workers.dev/

## Содержание

### Уровень 21

- [Лекция 1 — Claude Code в non-interactive mode](level21/lecture1/index.html)
- [Лекция 2 — Environment diagnostics](level21/lecture2/index.html)
- [Лекция 3 — GitHub Actions: переносимая схема CI](level21/lecture3/index.html)
- [Лекция 4 — Build и packaging automation](level21/lecture4/index.html)
- [Лекция 5 — Тесты в CI и разбор падений](level21/lecture5/index.html)

Дополнительно:

- [Практика вебинара — PulseDesk: delivery contract, CI gate и AI-diagnosis без checkout](practice/index.html)
- [Уровень 21 — 30 контрольных вопросов](level21/CONTROL_QUESTIONS.html)
- [Аудит покрытия презентации](COVERAGE.md)

## Статус

- Создан вебинар 17 и уровень 21.
- Добавлена лекция 1 уровня 21: non-interactive mode, три точки участия в delivery, bounded run, structured output, узкие permissions и примеры `claude -p`; синхронизировано с презентацией: advisory-роль AI-diagnosis, граница PR-код/секрет и граница release.
- Добавлена лекция 2 уровня 21: воспроизводимый локальный setup, сбор evidence, `EVIDENCE_LOG.md`, diagnostic request, три источника правды и безопасная работа с `.env.example`; синхронизировано с презентацией: кейс PulseDesk с `REPORT_TIMEZONE`, clean runner, config audit, worktree/`.worktreeinclude`, startup validation и deterministic config check.
- Добавлена лекция 3 уровня 21: GitHub Actions как граница проверки, workflow-файл, PR-check, bounded Claude run, permissions, artifacts и перенос паттерна на GitLab CI, Jenkins и Bitbucket Pipelines; синхронизировано с презентацией: gate и advisory, trust boundary verify/diagnose, same-repo/fork/Dependabot, workflow contract до YAML, явный failure path, diagnose без checkout, два способа позвать Claude в CI, artifacts/redaction/provenance.
- Добавлена лекция 4 уровня 21: build и packaging automation, контракт упаковки, multi-stage Dockerfile, smoke-check, README, `EVIDENCE_LOG.md` и различия локальной и runner-сборки; синхронизировано с презентацией: build один раз, artifact identity checksum/manifest, proposal vs evidence и граница release.
- Добавлена лекция 5 уровня 21: тесты в CI и разбор падений, CI verification, классификация ошибок, diagnostic request, targeted rerun, flaky-тесты и controlled fix; синхронизировано с презентацией: JSON schema `diagnosis.json`, untrusted data, `--max-turns`/`--max-budget-usd`, сквозной PulseDesk flow и delivery evidence.
- Добавлена ссылка на презентацию вебинара 17.
- Добавлена отдельная практика вебинара: PulseDesk — config audit, CI contract, verify/diagnose jobs, failure path, diagnosis schema, targeted rerun, build proposal.
- Добавлен `COVERAGE.md`; презентация вебинара 17 синхронизирована с лекциями, практикой и вопросами.
- Добавлены 30 контрольных вопросов уровня 21: 25 базовых по лекциям и 5 прикладных сценариев; созданы `level21/CONTROL_QUESTIONS.md` и `CONTROL_QUESTIONS.html`.

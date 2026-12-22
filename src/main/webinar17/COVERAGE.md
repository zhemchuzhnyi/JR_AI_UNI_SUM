# Покрытие вебинара 17

Сверка презентации вебинара 17 **«DevOps с Claude Code: окружение, CI/CD и build automation»** с пятью лекциями уровня 21 и практикой PulseDesk. Материалы покрывают все 15 смысловых блоков презентации: контракт конфигурации, clean runner, deterministic gate и advisory AI-diagnosis, разделение PR-кода и секретов, workflow до YAML, failure path, diagnose без checkout, artifacts/redaction/provenance, ограничения read-only Claude, сквозной сценарий PulseDesk, proposal vs evidence и границу release.

**Презентация:** https://ru-claude-code-17-c3a8.javarush-university.workers.dev/

## Матрица покрытия

| Блок презентации | Где покрыто | Статус |
|---|---|---|
| Локально зелёно. Delivery ещё не доказан | Лекция 2 (§10); практика, шаг 1 | Покрыто |
| `REPORT_TIMEZONE` есть в локальном `.env`, но отсутствует в `.env.example` и workflow | Лекция 2 (§10); практика, шаги 1–2 | Покрыто |
| Чистый runner проверяет полноту репозиторного контракта, а не ноутбук | Лекция 2 (§10); практика, шаги 1–2 | Покрыто |
| Сначала разбор локально, а не правка YAML | Лекция 2 (§10); практика, шаг 2 | Покрыто |
| Сравнение config inputs с `.env.example` и workflow, `unknowns`, продуктовое решение | Лекция 2 (§10); практика, шаг 2 | Покрыто |
| `claude -w smoke-check`, `.worktreeinclude` и чистое окружение без `.env` | Лекция 2 (§10); практика, шаг 1 | Покрыто |
| Gate и advisory: deterministic checks → required check policy → human merge decision | Лекция 3 (§7); практика, шаг 3 | Покрыто |
| Claude diagnosis — advisory, не trigger и не gate; его фраза не CI signal | Лекция 1 (§9); лекция 3 (§7); практика, шаг 3 | Покрыто |
| PR-код и secret живут в разных jobs | Лекция 1 (§9); лекция 3 (§8); практика, шаги 3–5 | Покрыто |
| Таблица `verify` vs `diagnose`: что получает и чего не получает каждый job | Лекция 3 (§8); практика, шаг 3 | Покрыто |
| Same-repo PR от человека; fork и Dependabot без AI-diagnosis | Лекция 3 (§8); практика, шаги 3, 5 | Покрыто |
| Read-only = отсутствие опасных capabilities и контекста, а не фраза «ничего не меняй» | Лекция 3 (§8); практика, шаг 5 | Покрыто |
| Workflow проектируют до YAML: event, runner, команды, artifacts, permissions, failure path, decision | Лекция 3 (§9); практика, шаг 3 | Покрыто |
| Карточка CI contract для PulseDesk и старт с deterministic verify | Лекция 3 (§9); практика, шаг 3 | Покрыто |
| Красный verify не запускает diagnose сам: `if: failure()`, `needs`, `always()`, guard для same-repo/Dependabot | Лекция 3 (§9); практика, шаг 4 | Покрыто |
| `shell: bash` / `pipefail` и `set -euo pipefail` внутри `verify.sh` | Лекция 3 (§9, §11); практика, шаг 4 | Покрыто |
| Clean runner вскрывает скрытое окружение: runtime, lockfile, config, commands, behavior | Лекция 2 (§10); практика, шаги 1–2 | Покрыто |
| `.nvmrc`, `npm ci`, schema + `.env.example`, project scripts, startup validation/config check | Лекция 2 (§10); практика, шаги 2–4 | Покрыто |
| Cache как скрытый input: clean vs cached install меняет verdict | Лекция 2 (§10); практика, шаг 2 | Покрыто |
| Secret-bearing job работает без checkout: `permissions: {}`, download artifact, pinned CLI | Лекция 3 (§10); практика, шаг 5 | Покрыто |
| `claude --bare -p`, `--tools ""`, `--max-turns`, `--no-session-persistence`, `--output-format json`, `--json-schema`, `jq -e` | Лекция 3 (§10); практика, шаг 5 | Покрыто |
| Смысл `--bare`, `--restricted`, `ANTHROPIC_API_KEY`, pinned версия CLI и проверка флагов через `claude --help` | Лекция 3 (§10); практика, шаг 5 | Покрыто |
| Два способа позвать Claude в CI: `anthropics/claude-code-action@v1` и pinned CLI в своём job | Лекция 3 (§10); практика, шаг 5 | Покрыто |
| `/install-github-app`: github.com + admin; выбор manual CLI для secret-bearing diagnosis | Лекция 3 (§10); практика, шаг 5 | Покрыто |
| Deterministic `verify` job остаётся скучным | Лекция 3 (§11); практика, шаг 4 | Покрыто |
| `contents: read`, `concurrency`, `timeout-minutes`, полные SHA actions, `ubuntu-latest` как moving base | Лекция 3 (§10–11); практика, шаг 4 | Покрыто |
| `verify.sh`: `set -euo pipefail`, дешёвые проверки раньше, build один раз, smoke и проверка artifact до upload | Лекция 3 (§11); лекция 4 (§7); практика, шаги 4, 6 | Покрыто |
| Что переживает runner: success artifact+checksum+manifest, failure redacted log+metadata, AI diagnosis+provenance | Лекция 3 (§12); лекция 4 (§7); практика, шаги 4, 6 | Покрыто |
| Redaction внутри `verify.sh`; не сохранять workspace, `.env`, credentials, debug-log, transcript | Лекция 3 (§12); практика, шаг 4 | Покрыто |
| `if-no-files-found: error` и минимально достаточный diagnostic artifact | Лекция 3 (§9, §12); практика, шаг 4 | Покрыто |
| Provenance: commit SHA + input digest + model/CLI version | Лекция 3 (§12); лекция 4 (§7); практика, шаги 4, 6 | Покрыто |
| Build один раз: smoke запускает тот же artifact, checksum связывает с commit | Лекция 4 (§7); практика, шаги 4, 6 | Покрыто |
| Rebuild между smoke и upload обесценивает зелёный smoke | Лекция 4 (§7); практика, шаг 4 | Покрыто |
| Read-only Claude разбирает красный job: schema `failure_type`/`evidence`/`next_check`, enum значений | Лекция 5 (§7); практика, шаг 5 | Покрыто |
| Schema проверяет форму, но не истинность; reviewer сверяет evidence с raw log | Лекция 5 (§7); практика, шаг 5 | Покрыто |
| `--max-turns` не ограничивает стоимость; `--max-budget-usd` с запасом; subagents учитываются | Лекция 5 (§7); практика, шаг 5 | Покрыто |
| `diagnosis.json` — untrusted data; поля не попадают в shell/permissions/expressions/автодействия | Лекция 5 (§7); практика, шаг 5 | Покрыто |
| `next_check` — обсуждение, а не команда для `run`, `eval` или автоматического rerun | Лекция 5 (§7); практика, шаг 5 | Покрыто |
| Падение `diagnose` не блокирует merge: job не required, raw evidence сохранён | Лекция 3 (§9); лекция 5 (§7); практика, шаг 5 | Покрыто |
| PulseDesk: от красного job к принятому artifact | Лекция 5 (§7); практика, шаги 1–6 | Покрыто |
| Jobs не делят workspace; named artifact связывает verify и diagnose | Лекция 3 (§10); лекция 5 (§7); практика, шаги 4–6 | Покрыто |
| Проверенная diagnosis меняет контракт, а не маскирует симптом; rerun без нового evidence ничего не диагностирует | Лекция 2 (§10); лекция 5 (§7); практика, шаги 2, 6 | Покрыто |
| Claude предлагает build contract по фактам репозитория: runtime/install/verify/artifact/smoke/unknowns | Лекция 4 (§7); практика, шаг 7 | Покрыто |
| Proposal не evidence; verdict даёт реальный run с exit code, log и artifact identity | Лекция 4 (§7); практика, шаг 7 | Покрыто |
| Финал: delivery evidence вместо works on my machine | Лекция 1 (§9); лекция 3 (§12); лекция 4 (§7); лекция 5 (§7); практика, шаг 6 | Покрыто |
| Release support ограничен draft release notes из принятого manifest; version bump/publish/deploy — отдельно | Лекция 1 (§9); лекция 4 (§7); практика, шаг 7 | Покрыто |
| Практика вебинара 17 | `webinar17/practice/` | Покрыто |
| Контрольные вопросы уровня 21 | `level21/CONTROL_QUESTIONS.html` | Покрыто |

## Что добавлено при синхронизации

Ничего не удалялось; существующие разделы лекций и практики сохранены, добавлены отсутствующие блоки презентации:

- **Лекция 1** — раздел 9: AI-diagnosis как advisory-слой, PR-код и секреты в разных jobs, merge по required check, граница release (только draft release notes; version bump/publish/deploy отдельно).
- **Лекция 2** — раздел 10: кейс PulseDesk с `REPORT_TIMEZONE`, clean runner и полнота репозиторного контракта, локальное воспроизведение без `.env`, worktree/`.worktreeinclude`, config audit, системный fix (startup validation, безопасный пример, CI env, deterministic config check), таблица источников правды, cache как скрытый input.
- **Лекция 3** — разделы 7–12: gate и advisory, trust boundary `verify`/`diagnose`, same-repo/fork/Dependabot, workflow contract до YAML, явный failure path, clean runner и детерминированный verify job, diagnose без checkout (`--bare`, `--tools ""`, schema, `jq`), два способа позвать Claude в CI, artifacts/redaction/provenance.
- **Лекция 4** — раздел 7: build один раз и artifact identity (checksum/manifest), proposal vs evidence для build contract, граница release.
- **Лекция 5** — раздел 7: JSON schema `diagnosis.json` (`failure_type`/`evidence`/`next_check`), schema vs истинность, `--max-turns`/`--max-budget-usd`, untrusted data и `next_check`, сквозной PulseDesk flow от красного verify до artifact checksum/manifest, финальная граница delivery evidence.
- **Практика** — добавлена отдельная папка `webinar17/practice/` с capstone-заданием PulseDesk: config audit, CI contract, verify/diagnose jobs, failure path, schema, diagnosis, targeted rerun, build proposal.
- **Ссылки и навигация** — добавлена ссылка на презентацию в `webinar17/README.md`, `level21/README.md`, `src/main/index.html`, `README.md`, `src/main/README.md`; практика и аудит покрытия добавлены в навигацию.

## Проверка практики

Практика `webinar17/practice/` проверена по блокам презентации:

| Требование презентации | Где в практике | Статус |
|---|---|---|
| Локально зелёный verify, чистый runner падает на `REPORT_TIMEZONE` | Исходная ситуация; шаг 1 | Покрыто |
| Разбор локально без правок YAML: реальный `smoke.log` и сравнение config inputs | Шаг 2 | Покрыто |
| Config contract: `.env.example`, startup validation, CI env, deterministic config check | Шаг 2 | Покрыто |
| Worktree и `.worktreeinclude` | Шаг 1 | Покрыто |
| CI contract до YAML и таблица trust boundary | Шаг 3 | Покрыто |
| Deterministic lane vs advisory lane, required check и human decision | Шаг 3 | Покрыто |
| Verify без секретов; diagnose без checkout и tools; same-repo/fork/Dependabot | Шаги 3–5 | Покрыто |
| Явный failure path с `if: failure()`, `needs`, `always()`, guard | Шаг 4 | Покрыто |
| Deterministic job: permissions, concurrency, timeout, SHA, project script | Шаг 4 | Покрыто |
| Redaction, build один раз, smoke того же artifact, checksum/manifest, provenance | Шаги 4, 6 | Покрыто |
| Diagnose без checkout: `permissions: {}`, pinned CLI, `--bare`, `--tools ""`, `--json-schema` | Шаг 5 | Покрыто |
| JSON schema и untrusted `diagnosis.json`, `next_check` не исполняется автоматически | Шаг 5 | Покрыто |
| Проверенный fix контракта и targeted rerun с evidence | Шаг 6 | Покрыто |
| Claude предлагает build contract, runner доказывает; граница release | Шаг 7 | Покрыто |
| Fallback без Claude/CI/Node/git | Последняя секция | Покрыто |

## Проверка наполненности

| Лекция | Содержательных разделов | Практика | Ключевые артефакты |
|---|---:|---|---|
| 1. Claude Code в non-interactive mode | 9 | есть | bounded run, structured output, границы delivery |
| 2. Environment diagnostics | 10 | есть | config audit, clean runner, worktree, источники правды |
| 3. GitHub Actions: переносимая схема CI | 12 | есть | CI contract, failure path, verify/diagnose, artifacts/redaction/provenance |
| 4. Build и packaging automation | 7 | есть | artifact identity, proposal vs evidence, release boundary |
| 5. Тесты в CI и разбор падений | 7 | есть | diagnosis schema, untrusted data, PulseDesk flow, targeted rerun |

- В каждой лекции ровно одна практика на 15–25 минут; она сохранена в конце.
- Отдельная практика вебинара: `webinar17/practice/`.
- 30 контрольных вопросов уровня 21: 25 базовых и 5 прикладных; статус обновлён под наличие практики и синхронизации.
- HTML валиден, относительные ссылки проверены.
- Нет реальных секретов и production-данных.

## Остаточные ограничения

- Точный синтаксис флагов `claude --bare`, `-p`, `--json-schema`, `--max-turns`, `--max-budget-usd` и поведение `--restricted` зависят от версии Claude Code; в практике и лекциях указано сверяться с `claude --help`.
- Имена версий actions и CLI в примерах приведены как ориентир; в реальном репозитории их нужно закреплять по актуальным SHA и проверять.
- `ubuntu-latest` остаётся moving base; воспроизводимость управляемых inputs не равна bit-for-bit образу машины.
- GitHub Actions и Claude CLI в практике могут быть заменены явно помеченной симуляцией; критерии проверки от этого не меняются.
- Презентация остаётся источником верхнего уровня; при её обновлении матрицу нужно пересобрать.

## Итог

Уровень 21 покрывает презентацию вебинара 17: config contract и clean runner, deterministic gate vs advisory diagnosis, разделение PR-кода и секретов, workflow contract до YAML, явный failure path, diagnose без checkout, artifacts/redaction/provenance, ограничения read-only Claude, сквозной PulseDesk flow, proposal vs evidence и границу release. Все пять лекций, практика PulseDesk и 30 контрольных вопросов собраны.

# Persistence & Recovery — Evidence Registry
# Сохранение и восстановление — реестр доказательств

**Case ID:** LOE-PERSIST-001  
**Registry version:** 1.0  
**Portfolio case status:** CLOSED  
**Implementation follow-up:** OPEN — test/fixture refactoring  
**Source baseline:** \`ExeteoS/Loom_of_Echo\` · \`Integration\` · \`332cb114132e6c2c260e4dbee5dc39325f4b21cd\`  
**Reported local test checkout:** \`b692d7aab06e23ef488ff49bb29f8653f1541f2a\`

## Русская версия

### 1. Назначение и статус закрытия

Этот документ фиксирует доказательную базу публичного инженерного кейса [Persistence & Recovery](README.md): какие утверждения подтверждаются исходным кодом, какие проверены тестами, где остаются ограничения и что не следует считать завершённой возможностью.

**Публичный кейс закрыт как документированный портфолио-материал.** Это означает, что его область исследования, источники, примеры реализации, результаты проверки и ограничения зафиксированы. Это не означает, что все подсистемы Persistence завершены или что известная ошибка теста устранена.

Отдельный follow-up остаётся открытым: тест Reinitialization требует согласования с текущим контрактом checkpoint envelope в рамках рефакторинга.

### 2. Базовые источники

| Источник | Путь в приватном репозитории | Blob SHA |
|---|---|---|
| Save / checkpoint lifecycle | \`VS Code/Project/js/save/save.js\` | \`cdd353ec9475491cbcc9ea9eeb9b0485527167a0\` |
| Map action lifecycle | \`VS Code/Project/js/systems/map/map.js\` | \`979bae6ed9b2d69e1750ac0756ff5e8de7e2b914\` |
| Canonical Pass state | \`VS Code/Project/js/systems/map/mapState.js\` | \`6ad560be5c2c35c17f499ce0133217fa9af9ceba\` |
| Save / restore focused tests | \`VS Code/Project/tests/map-save-restore-canvas.test.cjs\` | \`384fa1382c9530811c25a6ef45b01e83141f0233\` |
| Reinitialization focused tests | \`VS Code/Project/tests/persistence-reinitialization.test.cjs\` | \`274c0fe96826b408a4f114c0f000fc5ce69b417f\` |
| Persistence design and decision history | \`VS Code/Project/Progression/Systems/Persistence/SAVE-SYSTEM-STRUCTURE.md\` | \`f6f3ac45a807eb11c3cf02b5ebd3c6d426316c24\` |

Исходный репозиторий закрыт. Blob SHA позволяют идентифицировать использованные версии файлов, но не предоставляют публичного доступа к их содержимому.

### 3. Реестр утверждений и доказательств

| ID | Утверждение | Источник реализации | Проверка | Статус |
|---|---|---|---|---|
| P-01 | Checkpoint Envelope связывает Run, Pass, последовательность, родительскую точку, commit sequence, тип и safety flag | \`save.js\` — создание и валидация envelope | Тесты checkpoint lifecycle в \`map-save-restore-canvas.test.cjs\` | CONFIRMED |
| P-02 | Autosave перечитывается и валидируется до подтверждения Checkpoint Head | \`save.js\` — \`saveAutoSlot()\`, \`validateStoredSnapshot()\`, head validation | Проверки safe checkpoint и отказов записи в focused suite | CONFIRMED |
| P-03 | Pass является каноническим владельцем состояния Expedition; снимок содержит созданные этажи и параметры ещё не созданных | \`mapState.js\`, \`save.js\` | Тесты полной сериализации Pass и deterministic inputs | CONFIRMED |
| P-04 | Восстановление валидирует Pass до применения и не регенерирует уже созданные этажи | \`save.js\`, \`mapState.js\` | Restore tests, включая запрет вызова генератора при восстановлении | CONFIRMED |
| P-05 | До нового node action сохраняется безопасная точка; action start фиксируется отдельным небезопасным checkpoint | \`map.js\`, \`save.js\` | Тесты pre-action checkpoint, action-start commit и rollback при отказе записи | CONFIRMED |
| P-06 | После имитации перезапуска приложение восстанавливает ту же Expedition без повторной генерации | \`save.js\`, \`mapState.js\` | Тест simulated application restart | CONFIRMED |
| P-07 | Обычная PvE-смерть в проверенном сценарии возвращает игрока в Safe Zone того же этажа; повторный вызов после успешного commit не повторяет penalty в том же runtime | \`battle.js\`, \`mapState.js\`, \`save.js\` | Тесты death commit и validation | PARTIAL — успешный путь подтверждён; транзакционная устойчивость при сбое записи не доказана |
| P-08 | Reinitialization записывает новый checkpoint до очистки старых autosave | \`save.js\` — \`saveReinitializationCheckpoint()\` вызывает \`saveAutoSlot()\` до cleanup | Успешный сценарий теста сейчас падает на несовместимой с envelope фикстуре | REFACTORING — реализация показывает порядок, успешный сценарий тестом не подтверждён |
| P-09 | При ошибке записи нового Reinitialization checkpoint прежний autosave сохраняется | \`save.js\` | Тест \`failed Reinitialization checkpoint write leaves the previous autosaves intact\` проходит в локальном прогоне | CONFIRMED — в пределах симулированного отказа записи |

### 4. Зафиксированный прогон тестов

**Команда, переданная владельцем проекта:**

\`\`\`bash
node --test tests/map-save-restore-canvas.test.cjs tests/persistence-reinitialization.test.cjs
\`\`\`

**Результат локального терминала:**

| Метрика | Значение |
|---|---:|
| Tests | 34 |
| Passed | 33 |
| Failed | 1 |
| Skipped | 0 |
| Cancelled | 0 |
| Duration | 1035.116872 ms |

Результат предоставлен владельцем проекта из локального окружения. Это не CI-запуск и не независимый повторный прогон из публичного репозитория.

#### Единственный failing test

**Test:** \`Reinitialization checkpoint is written before old autosaves are pruned\`  
**Test file:** \`tests/persistence-reinitialization.test.cjs\`  
**Test declaration:** line 74  
**Failing assertion:** line 96  
**Observed assertion:** \`false !== true\`

Тестовая фикстура подменяет \`buildData()\` минимальным объектом, в котором отсутствует \`checkpoint\` envelope. Текущий \`saveAutoSlot()\` после записи перечитывает слот и вызывает \`validateStoredSnapshot()\`; эта валидация требует корректный checkpoint envelope. Поэтому сохранение возвращает \`false\`, и тест не доходит до проверки последующей очистки старых слотов.

**Техническая интерпретация:** имеющиеся данные указывают на рассогласование тестовой фикстуры с действующим контрактом сохранения. Это наиболее вероятная причина данного падения, но до обновления фикстуры и успешного повторного прогона её нельзя считать окончательно закрытой.

**Статус:** KNOWN TEST FAILURE · REFACTORING / CONTRACT ALIGNMENT.

Ошибка не скрывается и не засчитывается как успешный тест. В публичном кейсе она указана как открытая работа по рефакторингу тестового сценария и согласованию его fixture с checkpoint envelope.

### 5. Отдельное ограничение: death commit

В текущем death flow последствия обычной PvE-смерти применяются в runtime до записи итогового \`DEATH_COMMITTED\` checkpoint. Если запись checkpoint не подтверждается, реализация регистрирует ошибку, но не откатывает уже применённые последствия.

Следовательно:

- успешный death path подтверждён focused test;
- повторный вызов после успешного commit не применяет последствия повторно в проверенном runtime-сценарии;
- атомарность между применением последствий и записью checkpoint не доказана;
- exactly-once гарантия при аварийном завершении приложения не заявляется.

Это ограничение реализации, а не только тестовой фикстуры.

### 6. Границы подтверждения

**Подтверждено в рамках данного кейса:**

- checkpoint envelope и его валидация;
- повторное чтение и проверка autosave / Checkpoint Head;
- канонический Pass snapshot;
- сохранение generated floors и deterministic inputs для незаполненных floor slots;
- безопасная pre-action точка и отдельная фиксация начала действия;
- проверка Pass до применения;
- восстановление созданных этажей без повторной генерации;
- восстановление после симулированного перезапуска;
- успешный тестовый путь обычной PvE-смерти;
- сохранение прежнего autosave при симулированной ошибке записи Reinitialization checkpoint.

**Остаётся частичным или открытым:**

- успешный Reinitialization test после обновления fixture;
- rollback / atomicity death commit при отказе записи;
- crash recovery при внезапном закрытии браузера или потере процесса;
- восстановление всех вложенных режимов и подсистем;
- серверное хранение, аккаунты, синхронизация между устройствами;
- миграция старого Save V3 в V4;
- универсальная exactly-once гарантия.

### 7. Решение о закрытии кейса

Кейс LOE-PERSIST-001 получает статус:

**CLOSED — PORTFOLIO EVIDENCE COMPLETE, WITH OPEN IMPLEMENTATION FOLLOW-UP.**

Критерии закрытия публичного кейса выполнены:

- проблема и инженерное решение описаны;
- примеры кода привязаны к исходным файлам и blob SHA;
- тестовый результат указан без округления статуса до «всё прошло»;
- failing test идентифицирован и объяснён;
- ограничения реализации отделены от ограничений тестового покрытия;
- не заявлены серверная архитектура, полная атомарность или неподтверждённая готовность.

**Открытый follow-up, не блокирующий закрытие портфолио-кейса:**

\`LOE-PERSIST-REF-01\` — привести Reinitialization test fixture к текущему checkpoint envelope contract, повторно выполнить focused suite и обновить статус доказательства P-08 по фактическому результату.

После устранения ошибки следует обновить этот реестр и публичный кейс отдельным изменением. До этого текущий результат 33/34 остаётся официально зафиксированным для данной проверки.

---

## English Version

### 1. Purpose and Closure Status

This document records the evidence behind the public [Persistence & Recovery case](README.md): which claims are supported by source code, which have focused test coverage, what limitations remain, and which capabilities must not be presented as complete.

**The public case is closed as a portfolio artifact.** Its scope, sources, implementation excerpts, verification result, and limitations are documented. This does not mean that every Persistence subsystem is complete or that the known failing test has been fixed.

One implementation follow-up remains open: the Reinitialization test must be aligned with the current checkpoint-envelope contract as part of refactoring.

### 2. Source Baseline

| Source | Private repository path | Blob SHA |
|---|---|---|
| Save / checkpoint lifecycle | \`VS Code/Project/js/save/save.js\` | \`cdd353ec9475491cbcc9ea9eeb9b0485527167a0\` |
| Map action lifecycle | \`VS Code/Project/js/systems/map/map.js\` | \`979bae6ed9b2d69e1750ac0756ff5e8de7e2b914\` |
| Canonical Pass state | \`VS Code/Project/js/systems/map/mapState.js\` | \`6ad560be5c2c35c17f499ce0133217fa9af9ceba\` |
| Save / restore focused tests | \`VS Code/Project/tests/map-save-restore-canvas.test.cjs\` | \`384fa1382c9530811c25a6ef45b01e83141f0233\` |
| Reinitialization focused tests | \`VS Code/Project/tests/persistence-reinitialization.test.cjs\` | \`274c0fe96826b408a4f114c0f000fc5ce69b417f\` |
| Persistence design and decision history | \`VS Code/Project/Progression/Systems/Persistence/SAVE-SYSTEM-STRUCTURE.md\` | \`f6f3ac45a807eb11c3cf02b5ebd3c6d426316c24\` |

The source repository is private. Blob SHAs identify the reviewed file versions but do not make their contents publicly accessible.

### 3. Claim and Evidence Register

| ID | Claim | Implementation evidence | Verification | Status |
|---|---|---|---|---|
| P-01 | Checkpoint Envelope links Run, Pass, sequence, parent checkpoint, commit sequence, kind, and safety flag | \`save.js\` envelope creation and validation | Checkpoint lifecycle tests in \`map-save-restore-canvas.test.cjs\` | CONFIRMED |
| P-02 | Autosave is read back and validated before Checkpoint Head confirmation | \`save.js\` — \`saveAutoSlot()\`, \`validateStoredSnapshot()\`, head validation | Safe checkpoint and write-failure tests in focused suite | CONFIRMED |
| P-03 | Pass is the canonical owner of Expedition state; snapshots include generated floors and inputs for ungenerated floors | \`mapState.js\`, \`save.js\` | Full Pass serialization and deterministic-input tests | CONFIRMED |
| P-04 | Restore validates Pass before applying it and does not regenerate existing floors | \`save.js\`, \`mapState.js\` | Restore tests, including a generator-call guard | CONFIRMED |
| P-05 | A safe checkpoint is written before a new node action; action start is committed separately as unsafe | \`map.js\`, \`save.js\` | Pre-action checkpoint, action-start commit, and write-failure rollback tests | CONFIRMED |
| P-06 | A simulated application restart restores the same Expedition without regeneration | \`save.js\`, \`mapState.js\` | Simulated application restart test | CONFIRMED |
| P-07 | The tested ordinary PvE death path returns to the same floor Safe Zone; repeated handling after a successful commit does not reapply the penalty in the same runtime | \`battle.js\`, \`mapState.js\`, \`save.js\` | Death commit and validation tests | PARTIAL — successful path verified; transactional failure recovery not proven |
| P-08 | Reinitialization writes a new checkpoint before pruning old autosaves | \`save.js\` — \`saveReinitializationCheckpoint()\` calls \`saveAutoSlot()\` before cleanup | Successful test path currently fails because its fixture does not satisfy the envelope contract | REFACTORING — implementation shows the ordering; successful path is not test-confirmed |
| P-09 | A failed new Reinitialization checkpoint write preserves the previous autosave | \`save.js\` | \`failed Reinitialization checkpoint write leaves the previous autosaves intact\` passes in the reported local run | CONFIRMED — within the simulated write failure |

### 4. Recorded Test Run

**Command provided by the project owner:**

\`\`\`bash
node --test tests/map-save-restore-canvas.test.cjs tests/persistence-reinitialization.test.cjs
\`\`\`

**Observed local terminal result:**

| Metric | Value |
|---|---:|
| Tests | 34 |
| Passed | 33 |
| Failed | 1 |
| Skipped | 0 |
| Cancelled | 0 |
| Duration | 1035.116872 ms |

The result was supplied by the project owner from a local environment. It is not a CI run or an independent rerun from the public repository.

#### The single failing test

**Test:** \`Reinitialization checkpoint is written before old autosaves are pruned\`  
**Test file:** \`tests/persistence-reinitialization.test.cjs\`  
**Test declaration:** line 74  
**Failing assertion:** line 96  
**Observed assertion:** \`false !== true\`

The test fixture replaces \`buildData()\` with a minimal object that does not contain the required \`checkpoint\` envelope. The current \`saveAutoSlot()\` reads the slot back after writing and calls \`validateStoredSnapshot()\`; that validator requires a valid checkpoint envelope. The save therefore returns \`false\`, and the test never reaches its assertions about pruning the previous slots.

**Technical interpretation:** the available evidence points to a mismatch between the test fixture and the current persistence contract. This is the most likely cause of the failure, but it must not be considered resolved until the fixture is updated and the focused suite passes again.

**Status:** KNOWN TEST FAILURE · REFACTORING / CONTRACT ALIGNMENT.

The failure is not hidden or counted as a pass. The public case records it as open work to refactor the test scenario and align its fixture with the checkpoint-envelope contract.

### 5. Separate Limitation: Death Commit

The current ordinary PvE death flow applies gameplay consequences in runtime before writing the final \`DEATH_COMMITTED\` checkpoint. If the checkpoint write is not confirmed, the implementation records the failure but does not roll back consequences already applied.

Therefore:

- the successful death path is covered by a focused test;
- repeated handling after a successful commit does not reapply consequences in the tested runtime scenario;
- atomicity between applying consequences and writing the checkpoint is not proven;
- no exactly-once guarantee across abrupt application failure is claimed.

This is an implementation limitation, not merely a test-fixture issue.

### 6. Evidence Boundaries

**Confirmed within this case:**

- checkpoint envelope and validation;
- autosave read-back and Checkpoint Head validation;
- canonical Pass snapshot;
- persistence of generated floors and deterministic inputs for ungenerated floor slots;
- safe pre-action checkpoint and separate action-start commit;
- Pass validation before application;
- restore of generated floors without regeneration;
- recovery after a simulated restart;
- successful ordinary PvE death test path;
- preservation of the previous autosave during a simulated Reinitialization write failure.

**Partial or still open:**

- successful Reinitialization test after fixture alignment;
- death-commit rollback / atomicity on write failure;
- crash recovery after abrupt browser or process termination;
- recovery of every nested mode and subsystem;
- server storage, accounts, and cross-device synchronization;
- migration from Save V3 to V4;
- a universal exactly-once guarantee.

### 7. Closure Decision

Case LOE-PERSIST-001 receives the status:

**CLOSED — PORTFOLIO EVIDENCE COMPLETE, WITH OPEN IMPLEMENTATION FOLLOW-UP.**

The public case meets its closure criteria:

- the engineering problem and solution are documented;
- code excerpts are tied to source files and blob SHAs;
- the test result is reported without being presented as a full pass;
- the failing test is identified and explained;
- implementation limitations are distinguished from test-coverage limitations;
- no server architecture, full atomicity, or unverified readiness is claimed.

**Open follow-up that does not block portfolio-case closure:**

\`LOE-PERSIST-REF-01\` — align the Reinitialization test fixture with the current checkpoint-envelope contract, rerun the focused suite, and update evidence item P-08 based on the observed result.

After the issue is resolved, update this registry and the public case in a separate change. Until then, 33/34 remains the official recorded result for this verification run.

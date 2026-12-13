# Persistence & Recovery: Checkpoint-Based Expedition Continuity
# Сохранение и восстановление: непрерывность Expedition на основе контрольных точек

**Case ID:** LOE-PERSIST-001  
**Area:** Persistence · Checkpoint Lifecycle · State Recovery · Expedition Continuity  
**Project:** Loom of Echo  
**Role:** Project Owner · Game & Systems Designer · AI-assisted Development Lead  
**Status:** Portfolio evidence closed · core checkpoint and Pass-restore flows implemented · one known test failure tracked in refactoring

## Русская версия

### 1. Инженерная задача

Для Expedition недостаточно периодически сериализовать состояние в JSON. Система должна понимать, какое состояние можно безопасно восстановить, не допускать противоречий между Character, Run и картой, сохранять уже созданный маршрут и не запускать повторно действие, которое уже было зафиксировано.

Задача включала несколько взаимосвязанных требований:

- разделить постоянный профиль Character и состояние текущего Run;
- сохранять каноническое состояние Pass, включая созданные этажи и параметры ещё не созданных;
- отличать безопасную контрольную точку от состояния во время выполнения действия;
- проверять целостность снимка до изменения runtime;
- восстанавливать созданные этажи без повторной процедурной генерации;
- сохранять возможность продолжить Expedition после имитации перезапуска приложения.

### 2. Архитектурное решение

Система построена вокруг пяти связанных частей.

1. **Владение состоянием.** Character и Run логически разделены, хотя сериализуются в одном системном снимке. Каноническое состояние Expedition хранится в Pass (`LOE.mapState._pass`); старое `mapData` остаётся совместимой проекцией, а не источником восстановления.
2. **Checkpoint Envelope.** Каждый checkpoint связывает Run и Pass идентификаторами, содержит собственный ID, порядковый номер, родительский checkpoint, `commitSeq`, тип и признак безопасности.
3. **Запись и подтверждение.** Автосохранение записывается в слот, затем перечитывается и валидируется. После этого отдельно записывается Checkpoint Head, который также перечитывается и сверяется с сохранённым снимком.
4. **Граница действия.** Перед запуском нового действия сохраняется безопасная точка `NODE_ENTERED_PRE_ACTION`. При фактическом старте действия записывается `SUBSYSTEM_ACTIVE` с увеличением `commitSeq` и `safe: false`.
5. **Проверка и восстановление.** Сначала проверяются envelope, идентичность Run/Pass и структура Pass. Только после подготовки валидного снимка система применяет его к runtime.

### 3. Пример реализации: контрольная точка как проверяемый контракт

Фрагмент из `save.js` показывает, что envelope описывает не просто временную метку, а связь между последовательными состояниями Run:

```js
return {
    runId,
    passId,
    checkpointId: LOE.mapState?._createId
        ? LOE.mapState._createId('checkpoint')
        : 'checkpoint_' + Date.now().toString(36) + '_' + Math.random().toString(36).slice(2),
    sequence,
    parentCheckpointId,
    commitSeq,
    kind: options.kind || this.CHECKPOINT_KINDS.UNCLASSIFIED,
    safe: options.safe === true,
};
```

Валидатор проверяет согласованность идентификаторов и структуры envelope. В частности, checkpoint не принимается, если его Run или Pass расходится с данными снимка, отсутствует ID либо некорректны sequence/commit sequence или тип checkpoint.

Это создаёт явный контракт между сохранённым состоянием и точкой, на которую система собирается опереться при восстановлении.

### 4. Пример реализации: подтверждение записи

Автосохранение не считает успешным сам факт вызова `localStorage.setItem`. После записи система перечитывает слот, валидирует снимок и только затем фиксирует указатель на актуальную контрольную точку:

```js
localStorage.setItem(key, JSON.stringify(data));

const written = this.loadAutoSlot(slotIndex);
if (!written || !this.validateStoredSnapshot(written) ||
    written.checkpoint.checkpointId !== data.checkpoint.checkpointId) {
    return false;
}

localStorage.setItem(this.AUTO_HEAD_KEY, JSON.stringify(head));
const confirmed = this.loadCheckpointHead();

if (!confirmed || confirmed.slot !== head.slot ||
    confirmed.checkpointId !== head.checkpointId) {
    return false;
}
```

В реализации сверяются также Run ID, Pass ID и `commitSeq`. Поэтому Checkpoint Head не должен указывать на снимок, который не прошёл повторную проверку.

### 5. Пример реализации: безопасная граница действия

В `map.js` переход к новому узлу сначала фиксирует состояние до выполнения действия. Если запись не удалась, изменение позиции откатывается. Затем `resumePendingNode()` переводит попытку в `action_started` и записывает небезопасную контрольную точку с новым commit sequence:

```js
floor.pendingNodeAttempt = {
    attemptId: LOE.mapState._createId('node_attempt'),
    runId: LOE.mapState._pass.runId,
    passId: LOE.mapState._pass.passId,
    floorIndex: LOE.mapState._pass.currentFloor,
    nodeId: node.id,
    status: 'pending'
};

const saved = LOE.save?.saveCheckpoint?.({
    kind: LOE.save.CHECKPOINT_KINDS.NODE_ENTERED_PRE_ACTION,
    safe: true
});

if (!saved) {
    node.visited = previous.visited;
    floor.currentNodeId = previous.currentNodeId;
    floor.currentStep = previous.currentStep;
    floor.visitedNodes = previous.visitedNodes;
    floor.preparation = previous.preparation;
    floor.pendingNodeAttempt = previous.pendingNodeAttempt;
    LOE.mapState.syncLegacy();
    return false;
}
return this.resumePendingNode();
```

При старте действия система меняет статус попытки и записывает `SUBSYSTEM_ACTIVE` с `safe: false` и `incrementCommitSeq: true`. Если этот commit не подтверждён, статус попытки возвращается в `pending`, чтобы действие не считалось начатым.

Отдельный путь обрабатывает ранее посещённый узел как транзит: позиция сохраняется, но действие узла повторно не запускается.

### 6. Пример реализации: восстановление без повторной генерации

`restoreData()` проверяет версию и checkpoint envelope, затем проверяет канонический Pass и согласованность Run ID. При некорректном снимке функция возвращает отказ до применения нового Pass. Валидный снимок подготавливается и применяется через `mapState.applyPassSnapshot()`; генератор карты для восстановления уже созданного этажа не вызывается.

Тесты проверяют этот контракт напрямую: генератор заменяется функцией, которая выбрасывает исключение при вызове во время восстановления. Восстановление успешно проходит без вызова генератора, сохраняя идентификаторы, позицию, посещённые узлы и данные всех уже созданных этажей.

### 7. Проверка

Локально были запущены два фокусированных набора:

```bash
node --test tests/map-save-restore-canvas.test.cjs tests/persistence-reinitialization.test.cjs
```

**Фактический результат из локального терминала:**

| Показатель | Результат |
|---|---:|
| Тестов | 34 |
| Успешно | 33 |
| Провалено | 1 |
| Пропущено | 0 |
| Время | 1.04 сек |

Проверенные сценарии включают:

- сохранение полного Pass, включая все созданные этажи и входные данные генерации для ещё не созданных;
- проверку структуры Pass и отклонение противоречивых ссылок графа;
- отказ от legacy-снимка, содержащего только старое `mapData`;
- восстановление одного и нескольких созданных этажей без вызова генератора;
- отказ от некорректного снимка до изменения runtime;
- восстановление Expedition после имитации перезапуска приложения;
- сохранение безопасной точки до запуска действия и откат при ошибке записи;
- возврат в Safe Zone того же этажа после обычной PvE-смерти в тестовом сценарии;
- повторный вызов обработчика после успешного death commit без повторного применения потери Shards в том же runtime;
- сохранение старых autosave при имитированной ошибке записи нового checkpoint Reinitialization.

### 8. Непрошедший тест и границы доказательств

Единственный провал:

`Reinitialization checkpoint is written before old autosaves are pruned`

Тестовая фикстура подменяет `buildData()` объектом старого формата: в нём отсутствует обязательный `checkpoint` envelope. Текущий `saveAutoSlot()` перечитывает запись и вызывает `validateStoredSnapshot()`, который требует корректный envelope. Поэтому запись отвергается до очистки старых слотов, а тест получает `false` вместо ожидаемого `true`.

Текущая диагностика указывает на рассогласование тестовой фикстуры с контрактом checkpoint envelope: фикстура не создаёт обязательную структуру, которую проверяет `saveAutoSlot()`. Это рассматривается как известная ошибка тестового сценария и открытая задача этапа рефакторинга. До обновления фикстуры и успешного повторного прогона сценарий Reinitialization остаётся **неподтверждённым тестом**. В реализации при этом виден требуемый порядок: новый checkpoint записывается и проверяется через `saveAutoSlot()` до удаления остальных autosave.

Есть и более существенная граница: обработчик обычной PvE-смерти применяет игровые последствия в памяти до записи итогового death checkpoint. Если запись checkpoint не подтверждается, код фиксирует ошибку, но не откатывает уже применённые последствия. Поэтому текущие тесты подтверждают успешный сценарий и повторную обработку после успешной записи в рамках одного runtime, но не доказывают транзакционную атомарность или exactly-once поведение при аварийном завершении приложения.

### 9. Текущее состояние и ограничения

**Реализовано и покрыто фокусированными тестами:**

- checkpoint envelope и его валидация;
- autosave с повторным чтением и проверкой Checkpoint Head;
- канонический Pass snapshot;
- сохранение созданных этажей и параметров генерации незаполненных слотов;
- безопасная граница перед запуском действия и фиксация начала действия;
- проверка снимка до применения и восстановление без повторной генерации;
- базовый сценарий восстановления после имитации перезапуска;
- успешный тестовый сценарий обычной PvE-смерти с возвратом в Safe Zone.

**Реализовано, но подтверждено неполностью:**

- успешное завершение Reinitialization и очистка старых autosave: реализация содержит запись и проверку нового checkpoint до очистки; соответствующий тест не проходит из-за рассогласования fixture с envelope contract и находится в очереди рефакторинга;
- устойчивость death commit при сбое записи: текущая реализация не обеспечивает откат уже применённых последствий.

**Не реализовано или не подтверждено этим кейсом:**

- серверное хранилище, аккаунты и синхронизация между устройствами;
- миграция старого формата Save V3 в V4;
- полная атомарность записи и восстановления при аварийном завершении браузера;
- восстановление всех вложенных режимов и подсистем;
- универсальная гарантия exactly-once для любых действий и сбоев.

Текущая реализация использует локальный `localStorage` и относится к браузерному прототипу. Этот кейс не является заявлением о готовой серверной persistence-архитектуре.

### 10. Источники реализации и проверок

Исходный репозиторий Loom of Echo закрыт. Публично приведены только небольшие отобранные фрагменты реальной реализации.

| Материал | Путь в исходном репозитории | Blob SHA |
|---|---|---|
| Save и checkpoint lifecycle | `VS Code/Project/js/save/save.js` | `cdd353ec9475491cbcc9ea9eeb9b0485527167a0` |
| Map action lifecycle | `VS Code/Project/js/systems/map/map.js` | `979bae6ed9b2d69e1750ac0756ff5e8de7e2b914` |
| Canonical Pass state | `VS Code/Project/js/systems/map/mapState.js` | `6ad560be5c2c35c17f499ce0133217fa9af9ceba` |
| Save/restore tests | `VS Code/Project/tests/map-save-restore-canvas.test.cjs` | `384fa1382c9530811c25a6ef45b01e83141f0233` |
| Reinitialization tests | `VS Code/Project/tests/persistence-reinitialization.test.cjs` | `274c0fe96826b408a4f114c0f000fc5ce69b417f` |

**Evidence registry:** [Persistence & Recovery — Evidence Registry](EVIDENCE-REGISTRY.md)  
**Case closure:** CLOSED — portfolio evidence complete; implementation follow-up `LOE-PERSIST-REF-01` remains open.  
**Source baseline:** private repository `Integration` · `332cb114132e6c2c260e4dbee5dc39325f4b21cd`  
**Local test checkout reported:** `b692d7aab06e23ef488ff49bb29f8653f1541f2a`  
**Verification scope:** two focused test files, 33/34 passed. The local terminal output was supplied by the project owner; the run is not presented as a CI result.

---

## English Version

### 1. Engineering Problem

Serializing the game state to JSON is not enough for an Expedition system. Recovery must distinguish safe states from in-progress actions, prevent contradictions between Character, Run, and map state, preserve generated route data, and avoid replaying an action that has already been committed.

The work addressed several connected requirements:

- separate persistent Character profile data from the current Run;
- persist the canonical Pass state, including generated floors and deterministic inputs for floors not generated yet;
- distinguish safe checkpoints from states inside an action lifecycle;
- validate snapshots before mutating runtime state;
- restore generated floors without running procedural generation again;
- resume an Expedition after a simulated application restart.

### 2. Engineering Approach

The implementation is organized around five parts.

1. **State ownership.** Character and Run are logically separate domains, although they are serialized into one system-managed snapshot. The canonical Expedition state is owned by Pass (`LOE.mapState._pass`); legacy `mapData` is a compatibility projection, not the recovery source.
2. **Checkpoint Envelope.** Each checkpoint records Run and Pass identities, its own ID, sequence, parent checkpoint, `commitSeq`, kind, and safety flag.
3. **Write confirmation.** An autosave is written to a slot, read back, and validated. Only then is the Checkpoint Head written and read back for comparison with the stored snapshot.
4. **Action boundary.** A safe `NODE_ENTERED_PRE_ACTION` checkpoint is written before a new node action starts. Action start is then committed as `SUBSYSTEM_ACTIVE` with an incremented `commitSeq` and `safe: false`.
5. **Validation and restore.** The envelope, Run/Pass identity, and Pass structure are validated first. Only a prepared valid snapshot is applied to runtime.

### 3. Implementation Example: Checkpoint as a Contract

The excerpt from `save.js` shows that an envelope records more than a timestamp. It links sequential states within a Run:

```js
return {
    runId,
    passId,
    checkpointId: LOE.mapState?._createId
        ? LOE.mapState._createId('checkpoint')
        : 'checkpoint_' + Date.now().toString(36) + '_' + Math.random().toString(36).slice(2),
    sequence,
    parentCheckpointId,
    commitSeq,
    kind: options.kind || this.CHECKPOINT_KINDS.UNCLASSIFIED,
    safe: options.safe === true,
};
```

The validator checks identity consistency and envelope structure. A checkpoint is rejected when its Run or Pass differs from the snapshot, its ID is missing, its sequence fields are invalid, or its kind is not allowed.

This establishes an explicit contract between the stored state and the recovery point selected by the system.

### 4. Implementation Example: Confirming a Write

An autosave does not treat a successful `localStorage.setItem` call as sufficient proof. The implementation reads the slot back, validates the snapshot, and only then commits the pointer to the current checkpoint:

```js
localStorage.setItem(key, JSON.stringify(data));

const written = this.loadAutoSlot(slotIndex);
if (!written || !this.validateStoredSnapshot(written) ||
    written.checkpoint.checkpointId !== data.checkpoint.checkpointId) {
    return false;
}

localStorage.setItem(this.AUTO_HEAD_KEY, JSON.stringify(head));
const confirmed = this.loadCheckpointHead();

if (!confirmed || confirmed.slot !== head.slot ||
    confirmed.checkpointId !== head.checkpointId) {
    return false;
}
```

The full implementation also compares Run ID, Pass ID, and `commitSeq`. The Checkpoint Head therefore cannot be accepted merely because a storage write returned without throwing.

### 5. Implementation Example: Safe Action Boundary

In `map.js`, entering a new node first persists the state before its action is executed. If the write fails, the position change is rolled back. Then `resumePendingNode()` changes the attempt status to `action_started` and writes an unsafe checkpoint with a new commit sequence:

```js
floor.pendingNodeAttempt = {
    attemptId: LOE.mapState._createId('node_attempt'),
    runId: LOE.mapState._pass.runId,
    passId: LOE.mapState._pass.passId,
    floorIndex: LOE.mapState._pass.currentFloor,
    nodeId: node.id,
    status: 'pending'
};

const saved = LOE.save?.saveCheckpoint?.({
    kind: LOE.save.CHECKPOINT_KINDS.NODE_ENTERED_PRE_ACTION,
    safe: true
});

if (!saved) {
    node.visited = previous.visited;
    floor.currentNodeId = previous.currentNodeId;
    floor.currentStep = previous.currentStep;
    floor.visitedNodes = previous.visitedNodes;
    floor.preparation = previous.preparation;
    floor.pendingNodeAttempt = previous.pendingNodeAttempt;
    LOE.mapState.syncLegacy();
    return false;
}
return this.resumePendingNode();
```

When the action starts, the system changes the attempt status and writes `SUBSYSTEM_ACTIVE` with `safe: false` and `incrementCommitSeq: true`. If this commit is not confirmed, the attempt returns to `pending` rather than being treated as started.

A separate path treats a previously visited node as transit: the new position is saved, but the node action is not replayed.

### 6. Implementation Example: Restore Without Regeneration

`restoreData()` validates the save version and checkpoint envelope, then validates the canonical Pass and Run identity. An invalid snapshot is rejected before the new Pass is applied. A valid snapshot is prepared and applied through `mapState.applyPassSnapshot()`; the map generator is not called to recreate an already generated floor.

The tests exercise this contract directly by replacing the generator with a function that throws if called during restore. Restoration succeeds without invoking it and preserves identities, position, visited nodes, and the data of all previously generated floors.

### 7. Verification

Two focused test suites were run locally:

```bash
node --test tests/map-save-restore-canvas.test.cjs tests/persistence-reinitialization.test.cjs
```

**Observed local terminal result:**

| Metric | Result |
|---|---:|
| Tests | 34 |
| Passed | 33 |
| Failed | 1 |
| Skipped | 0 |
| Duration | 1.04 sec |

Covered scenarios include:

- serialization of the complete Pass, including generated floors and generation inputs for ungenerated floors;
- Pass validation and rejection of contradictory graph references;
- rejection of legacy snapshots containing only the old `mapData`;
- restoration of one or more generated floors without invoking the generator;
- rejection of invalid snapshots before runtime mutation;
- Expedition restoration after a simulated application restart;
- safe checkpointing before action start and rollback on a write failure;
- return to the Safe Zone of the same floor after ordinary PvE death in the tested scenario;
- repeated death-handler invocation after a successful commit without reapplying shard loss in the same runtime;
- preservation of previous autosaves when a simulated new Reinitialization checkpoint write fails.

### 8. Failed Test and Evidence Boundaries

The only failing test is:

`Reinitialization checkpoint is written before old autosaves are pruned`

Its fixture replaces `buildData()` with an older object shape that does not contain the required `checkpoint` envelope. The current `saveAutoSlot()` reads the written entry back and calls `validateStoredSnapshot()`, which requires a valid envelope. The entry is therefore rejected before old slots are pruned, and the test receives `false` instead of the expected `true`.

The current diagnosis points to a mismatch between the test fixture and the checkpoint-envelope contract: the fixture does not create the required structure validated by `saveAutoSlot()`. This is tracked as a known test-scenario failure and an open refactoring task. Until the fixture is aligned and the test passes on a fresh run, successful Reinitialization remains **not confirmed by the test suite**. The implementation does show the intended ordering: the new checkpoint is written and validated through `saveAutoSlot()` before other autosaves are removed.

There is also a more important boundary. The ordinary PvE death handler applies gameplay consequences in memory before writing the final death checkpoint. If that checkpoint write is not confirmed, the code records the failure but does not roll back consequences already applied. The current tests therefore establish the successful path and repeated handling after a successful write within one runtime, but they do not prove transactional atomicity or exactly-once behavior across an abrupt application failure.

### 9. Current State and Limitations

**Implemented and covered by focused tests:**

- checkpoint envelope and validation;
- autosave read-back validation and Checkpoint Head confirmation;
- canonical Pass snapshot;
- persistence of generated floors and generation inputs for ungenerated slots;
- safe pre-action boundary and action-start commit;
- snapshot validation before application and restore without regeneration;
- basic recovery after a simulated application restart;
- successful ordinary PvE death test path returning to the Safe Zone.

**Implemented, but incompletely verified:**

- successful Reinitialization and cleanup of old autosaves: the implementation writes and validates the new checkpoint before cleanup; the corresponding test fails because its fixture does not match the envelope contract and is tracked for refactoring;
- death-commit behavior when checkpoint writing fails: the current implementation does not roll back consequences already applied.

**Not implemented or not established by this case:**

- server-side storage, accounts, and cross-device synchronization;
- migration from the old Save V3 format to V4;
- full write/restore atomicity during abrupt browser termination;
- recovery contracts for every nested mode and subsystem;
- a universal exactly-once guarantee for all actions and failure modes.

The current implementation uses local `localStorage` and belongs to a browser prototype. This case does not claim a production server-persistence architecture.

### 10. Implementation and Test References

The Loom of Echo source repository is private. This public case contains only selected, small excerpts from the actual implementation.

| Material | Source repository path | Blob SHA |
|---|---|---|
| Save and checkpoint lifecycle | `VS Code/Project/js/save/save.js` | `cdd353ec9475491cbcc9ea9eeb9b0485527167a0` |
| Map action lifecycle | `VS Code/Project/js/systems/map/map.js` | `979bae6ed9b2d69e1750ac0756ff5e8de7e2b914` |
| Canonical Pass state | `VS Code/Project/js/systems/map/mapState.js` | `6ad560be5c2c35c17f499ce0133217fa9af9ceba` |
| Save/restore tests | `VS Code/Project/tests/map-save-restore-canvas.test.cjs` | `384fa1382c9530811c25a6ef45b01e83141f0233` |
| Reinitialization tests | `VS Code/Project/tests/persistence-reinitialization.test.cjs` | `274c0fe96826b408a4f114c0f000fc5ce69b417f` |

**Source baseline:** private repository `Integration` · `332cb114132e6c2c260e4dbee5dc39325f4b21cd`  
**Reported local test checkout:** `b692d7aab06e23ef488ff49bb29f8653f1541f2a`  
**Verification scope:** two focused test files, 33/34 passed. The local terminal output was provided by the project owner; this is not presented as a CI result.


## Related Engineering Cases / Связанные инженерные кейсы

- [Procedural Generation](../procedural-generation/README.md) — covers the generation and validation of the route graph whose state must remain consistent through persistence and recovery.
- [AI Agent Governance & Verification](../ai-agent-workflow/README.md) — documents the task boundaries, instruction model, and verification workflow used to organize AI-assisted engineering work. Its initial instruction tests are available in [Instruction Conformance Tests](../ai-agent-workflow/INSTRUCTION-CONFORMANCE-TESTS.md).

Связанные направления: [Procedural Generation](../procedural-generation/README.md) описывает создание и проверку графа маршрута, а [AI Agent Governance & Verification](../ai-agent-workflow/README.md) — управление задачами, инструкциями и проверкой AI-assisted разработки.

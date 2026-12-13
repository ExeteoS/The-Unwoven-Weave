# Procedural Generation: Building a Valid Route Graph
# Процедурная генерация: построение корректного графа маршрута

**Case ID:** LOE-MAP-001  
**Area:** Procedural Generation · Graph Validation · Deterministic Generation  
**Project:** Loom of Echo  
**Role:** Project Owner · Game & Systems Designer · AI-assisted Development Lead  
**Status:** Implemented foundation · focused test suite passed

## Русская версия

### 1. Задача

В Loom of Echo исследовательская карта строится процедурно. Недостаточно создать набор случайных узлов: результат должен оставаться проходимым, сохранять обязательный маршрут через босса и обеспечивать корректные переходы между этапами.

Ключевая инженерная задача заключалась в том, чтобы отделить создание структуры карты от проверки её инвариантов и иметь возможность воспроизводить результат по seed.

### 2. Принятое решение

Генерация организована как последовательный pipeline:

1. **Boss Placement** — выбор позиции обязательного босса.
2. **Stage Factory** — формирование структуры этапов.
3. **Node Factory** — создание узлов и назначение типов.
4. **Edge Generator** — построение связей между узлами.
5. **Connectivity Validator** — проверка структурных ограничений, достижимости и обязательного маршрута.

Для случайных процессов используются отдельные RNG-потоки: один управляет структурой карты, другой — выбором шаблонов противников. Это снижает взаимное влияние независимых случайных решений.

### 3. Пример реализации: независимые RNG-потоки

Фрагмент из `mapGenerator.js`:

```js
const actualSeed = Number.isFinite(seed)
    ? (Math.trunc(seed) >>> 0)
    : Math.floor(Math.random() * 1e9);

const rng = createRng(actualSeed);
const enemyRng = createRng((actualSeed ^ 0x9e3779b9) >>> 0);

const bossStep = LOE.bossPlacer.placeBoss(rng);
const stageDefs = LOE.stageFactory.createStages(bossStep, rng);
```

**Зачем это сделано:** выбор шаблона противника не должен сдвигать последовательность случайных значений, от которой зависит структура карты. Разделение потоков делает генерацию более управляемой и упрощает воспроизводимость.

### 4. Пример реализации: проверка достижимости

Валидатор использует обход графа в прямом и обратном направлениях. Прямой обход отвечает на вопрос, достижим ли узел от входа; обратный — существует ли для узла путь к выходу.

Упрощённый фрагмент фактической реализации:

```js
const forwardReachable = function (startId) {
  const seen = new Set([String(startId)]);
  const stack = [String(startId)];

  while (stack.length) {
    const n = node(stack.pop());
    if (!n) continue;

    for (const nid of n.next || []) {
      if (!seen.has(String(nid))) {
        seen.add(String(nid));
        stack.push(String(nid));
      }
    }
  }

  return seen;
};
```

Проверка не ограничивается наличием связей между соседними этапами. Она подтверждает достижимость узлов от входа и наличие пути к выходу, а также проверяет обязательные ограничения маршрута босса.

### 5. Проверка

Фокусированный набор тестов запущен в терминале VS Code:

```bash
node --test tests/map-graph.test.cjs
```

**Фактический результат запуска, предоставленный из локального терминала:**

| Показатель | Результат |
|---|---:|
| Тестов | 12 |
| Успешно | 12 |
| Ошибок | 0 |
| Пропущено | 0 |
| Общее время | 16.23 сек |
| Seed в основном сценарии | 1 000 |

Дополнительная диагностика MAP-GRAPH-02C-FIX:

| Метрика | Результат |
|---|---:|
| Среднее число обычных узлов на этапе | 3.513 |
| Диапазон обычных узлов | 2–5 |
| Среднее число рёбер на обычный переход | 5.897 |
| Максимум исходящих связей | 3 |
| Случаи сходимости | 1 000 |
| Недостижимые узлы | 0 |
| Непокрытые узлы | 0 |
| Дублирующиеся связи | 0 |
| Некорректные графы после генерации | 0 |

Набор включает проверки 1 000 seed, принудительное размещение босса на этапах 12–14, воспроизводимость генерации, сходимость, обнаружение нарушений и восстановление повреждённого графа.

### 6. Что подтверждено

- Генерация проходит проверку на 1 000 seed в тестовом сценарии.
- Все узлы тестовых графов достижимы от входа и имеют путь к выходу.
- Обязательный маршрут через босса сохраняется в проверяемых сценариях.
- Повторная генерация с тем же seed воспроизводит структуру графа и полное состояние сгенерированных узлов в соответствующих тестах.
- Валидатор собирает нарушения и поддерживает исправление повреждённого графа.
- Выбор шаблонов противников использует переданный генератор случайных чисел.

### 7. Ограничения и точность доказательств

- Результат 12/12 относится только к фокусированному набору `map-graph.test.cjs`, а не ко всему проекту.
- Вывод терминала не содержит SHA локального checkout. Поэтому запуск фиксируется как фактический локальный прогон, но не заявляется как криптографически привязанный к конкретному commit.
- В качестве исходного снимка реализации для приведённых фрагментов указан `Integration` HEAD `332cb114132e6c2c260e4dbee5dc39325f4b21cd`.
- Проверка не доказывает детерминированность всех игровых систем и всех случайных процессов проекта.
- Этот кейс не является заявлением о завершённости всей карты, всех Depth или игрового цикла.

### 8. Источники реализации

Исходный репозиторий Loom of Echo закрыт. В публичном кейсе приведены небольшие фрагменты реальной реализации; полный исходный код не публикуется.

| Материал | Путь в исходном репозитории | Blob SHA |
|---|---|---|
| Генератор карты | `VS Code/Project/js/systems/map/mapGenerator.js` | `54229ede8f14f41c7bbe21a088749f1dcbdb135f` |
| Валидатор графа | `VS Code/Project/js/systems/map/connectivityValidator.js` | `c17331c631f7550b15c6787ad16acf042b42246f` |
| Тесты графа | `VS Code/Project/tests/map-graph.test.cjs` | `106854b9d7125bb24fc2d53a2293f8b825454de2` |

**Source baseline:** `Integration` · `332cb114132e6c2c260e4dbee5dc39325f4b21cd`  
**Verification:** локальный запуск `node --test tests/map-graph.test.cjs`, результат 12/12.

---

## English Version

### 1. Problem

Loom of Echo builds its exploration map procedurally. Generating random nodes is not enough: the resulting graph must remain traversable, preserve the mandatory boss route, and maintain valid transitions between stages.

The engineering challenge was to separate graph construction from invariant validation and make generation reproducible through a seed.

### 2. Engineering Decision

Generation is organized as a pipeline:

1. **Boss Placement** — selects the mandatory boss position.
2. **Stage Factory** — defines the stage structure.
3. **Node Factory** — creates nodes and assigns node types.
4. **Edge Generator** — builds connections between nodes.
5. **Connectivity Validator** — checks structural constraints, reachability, and the mandatory route.

Separate RNG streams are used for map structure and enemy-template selection. This reduces interference between independent random decisions.

### 3. Implementation Example: Independent RNG Streams

Excerpt from `mapGenerator.js`:

```js
const actualSeed = Number.isFinite(seed)
    ? (Math.trunc(seed) >>> 0)
    : Math.floor(Math.random() * 1e9);

const rng = createRng(actualSeed);
const enemyRng = createRng((actualSeed ^ 0x9e3779b9) >>> 0);

const bossStep = LOE.bossPlacer.placeBoss(rng);
const stageDefs = LOE.stageFactory.createStages(bossStep, rng);
```

**Rationale:** enemy-template selection should not shift the random sequence that determines map structure. Separate streams make generation easier to control and reproduce.

### 4. Implementation Example: Reachability Validation

The validator traverses the graph in both forward and reverse directions. Forward traversal determines whether a node can be reached from the entry; reverse traversal determines whether a path from that node to the exit exists.

Simplified excerpt from the actual implementation:

```js
const forwardReachable = function (startId) {
  const seen = new Set([String(startId)]);
  const stack = [String(startId)];

  while (stack.length) {
    const n = node(stack.pop());
    if (!n) continue;

    for (const nid of n.next || []) {
      if (!seen.has(String(nid))) {
        seen.add(String(nid));
        stack.push(String(nid));
      }
    }
  }

  return seen;
};
```

Validation goes beyond checking connections between adjacent stages. It verifies entry-to-node reachability, node-to-exit reachability, and mandatory boss-route constraints.

### 5. Verification

The focused test suite was run in the VS Code terminal:

```bash
node --test tests/map-graph.test.cjs
```

**Observed local test result, provided from the terminal output:**

| Metric | Result |
|---|---:|
| Tests | 12 |
| Passed | 12 |
| Failed | 0 |
| Skipped | 0 |
| Total duration | 16.23 sec |
| Seeds in the main scenario | 1,000 |

Additional MAP-GRAPH-02C-FIX diagnostics:

| Metric | Result |
|---|---:|
| Average ordinary nodes per stage | 3.513 |
| Ordinary node range | 2–5 |
| Average edges per normal transition | 5.897 |
| Maximum outgoing connections | 3 |
| Convergence cases | 1,000 |
| Unreachable nodes | 0 |
| Uncovered nodes | 0 |
| Duplicate edges | 0 |
| Invalid graphs after generation | 0 |

The suite covers 1,000 seeds, forced boss placement on stages 12–14, deterministic regeneration, convergence, violation reporting, and repair of a damaged graph.

### 6. Verified Outcomes

- Generation passes the 1,000-seed test scenario.
- Every node in the tested graphs is reachable from the entry and has a path to the exit.
- The mandatory boss route is preserved in the tested scenarios.
- Repeating generation with the same seed reproduces the graph structure and the complete generated node state in the corresponding tests.
- The validator collects violations and supports repair of a damaged graph.
- Enemy-template selection uses the supplied random-number generator.

### 7. Limitations and Evidence Scope

- The 12/12 result applies only to the focused `map-graph.test.cjs` suite, not to the entire project.
- The terminal output does not include the local checkout SHA. The run is therefore recorded as an observed local test run, not as a cryptographically pinned execution against a specific commit.
- The source snapshot used for the excerpts is `Integration` HEAD `332cb114132e6c2c260e4dbee5dc39325f4b21cd`.
- These tests do not establish determinism across every game system or every random process in the project.
- This case does not claim that all map features, Depth layers, or the complete gameplay loop are finished.

### 8. Implementation References

The Loom of Echo source repository is private. This public case includes small excerpts from the actual implementation; the full source code is not published.

| Material | Source repository path | Blob SHA |
|---|---|---|
| Map generator | `VS Code/Project/js/systems/map/mapGenerator.js` | `54229ede8f14f41c7bbe21a088749f1dcbdb135f` |
| Graph validator | `VS Code/Project/js/systems/map/connectivityValidator.js` | `c17331c631f7550b15c6787ad16acf042b42246f` |
| Graph tests | `VS Code/Project/tests/map-graph.test.cjs` | `106854b9d7125bb24fc2d53a2293f8b825454de2` |

**Source baseline:** `Integration` · `332cb114132e6c2c260e4dbee5dc39325f4b21cd`  
**Verification:** local run of `node --test tests/map-graph.test.cjs`, result 12/12.


## Related Engineering Cases / Связанные инженерные кейсы

- [Persistence & Recovery](../persistence-recovery/README.md) — extends the engineering evidence from valid route generation to preserving and restoring expedition state across checkpoints.
- [AI Agent Governance & Verification](../ai-agent-workflow/README.md) — documents the task boundaries, instruction model, and verification workflow used to organize AI-assisted engineering work. Its initial instruction tests are available in [Instruction Conformance Tests](../ai-agent-workflow/INSTRUCTION-CONFORMANCE-TESTS.md).

Связанные направления: [Persistence & Recovery](../persistence-recovery/README.md) рассматривает сохранение и восстановление состояния экспедиции, а [AI Agent Governance & Verification](../ai-agent-workflow/README.md) описывает управление задачами, инструкциями и проверкой AI-assisted разработки.

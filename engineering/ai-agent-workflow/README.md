# AI Agent Governance & Verification
# Управление и проверка AI-агентов

**Case ID:** LOE-AGENT-001  
**Area:** AI-assisted Development · Agent Governance · Instruction Architecture · Verification  
**Project:** Loom of Echo  
**Role:** Project Owner · Game & Systems Designer · AI-assisted Development Lead  
**Status:** Public evidence updated · initial governance conformance tests published; testing remains in progress  
**Evidence cutoff:** 13 December 2026

## Русская версия

### 1. Инженерная задача

При использовании AI-инструментов в разработке недостаточно подготовить хороший запрос. Необходимо определить, кто вправе принимать решения, какие области доступны каждому исполнителю, как задаётся граница задачи и каким образом результат проверяется до принятия.

В Loom of Echo управление агентами оформлено как отдельный инженерный процесс. Его задача — удерживать связь между решениями владельца, проектными инструкциями, ограниченным исполнением, проверкой изменений и окончательной приёмкой.

### 2. Модель ролей и полномочий

Проект разделяет три уровня участников:

- **Владелец проекта** определяет цели и приоритеты, утверждает значимые архитектурные решения, разрешает расширение scope, принимает результат и контролирует Git write/synchronization operations.
- **Phantasm и NeXuS (Claude)** определены как равноправные постоянные технические партнёры. Они могут вести назначенные задачи, проектировать, реализовывать в разрешённых областях, поддерживать техническую документацию и независимо проверять работу друг друга.
- **Локальные исполнители**, включая GitHub Copilot, получают ограниченные задачи в `VS Code/Project/`. Они не наследуют полномочия технических партнёров и не могут самостоятельно менять документацию, защищённые области или Git-состояние.

Это модель полномочий и процесса, а не утверждение о наличии автономной мультиагентной платформы.

### 3. Архитектура инструкций

Правила разделены по уровню и назначению:

| Источник | Назначение |
|---|---|
| `PROJECT_WORKFLOW.md` | Общие полномочия, источники истины и регламент проекта |
| `VS Code/Project/AGENTS.md` | Обязательный маршрут контекста и границы локальной рабочей области |
| `VS Code/Project/.github/copilot-instructions.md` | Дополнительные правила для GitHub Copilot |
| `Progression/AGENTS.md` | Управление технической документацией |
| `AGENT-PARTNER-PROTOCOL.md` | Полномочия и жизненный цикл задач технических партнёров |
| `AGENT-ECOSYSTEM.md` | Роли, доступ и подтверждённые сведения о конфигурации инструментов |
| `AGENT-AUTOMATION-STACK.md` | Целевая архитектура автоматизации и будущие проверки |

Специализированные инструкции дополняют общие правила, но не отменяют их. Наличие файла подтверждает документированное правило, но само по себе не доказывает его загрузку конкретным инструментом.

### 4. Жизненный цикл задачи

Документированный процесс:

`Analyze → Define scope → Owner approval → Execute → Verify → Report → Owner acceptance`

Каждая задача задаёт цель, допустимые файлы, исключения, ожидаемое поведение и критерии приёмки. Один исполнитель изменяет общий набор файлов за раз. Расширение задачи или изменение архитектурного контракта требует отдельного разрешения.

Разрешение редактировать файлы не означает разрешения создавать commit. Разрешение на commit не означает разрешения на push. Git-операции авторизуются отдельно владельцем проекта.

### 5. Практический пример: GitHub Copilot

**Контекст.** В локальном окружении Linux Mint первоначальная попытка доступа к Copilot Chat была ограничена сетевым доступом. После настройки VPN доступ восстановился.

**Задача.** Copilot получил ограниченное задание по тестам Lore Fragments: работать только с `tests/lore-fragments.test.cjs`, не менять production code и проверить результат фокусированным запуском.

**Наблюдаемый результат:**

- изменён только `tests/lore-fragments.test.cjs` по отчёту Copilot и последующей проверке `git status --short`;
- `node --test tests/lore-fragments.test.cjs` — 24/24 теста пройдены;
- `git diff --check` — ошибок форматирования diff не обнаружено;
- копия `Integrated-Prototype/` не изменялась;
- commit и push не выполнялись.

**Граница приёмки.** Полный diff ещё не был показан для независимой проверки: первоначальная команда просмотра использовала неверный путь. Поэтому результат исполнения и тестовый прогон зафиксированы, но окончательная приёмка владельцем остаётся открытой.

Этот эпизод демонстрирует не только делегирование ограниченной задачи, но и действие контрольного шлюза: успешный отчёт и тесты не заменяют просмотр diff и принятие результата владельцем.

### 6. Независимая проверка и реальные инженерные эпизоды

Другие наблюдаемые эпизоды:

- **Claude / package metadata.** Коммит `b692d7aab06e23ef488ff49bb29f8653f1541f2a` обновил repository metadata в двух `package.json`.
- **Документационная интеграция.** Сравнение диапазона `b692d7a...332cb114` показало четыре коммита и семь изменённых документационных файлов; игровые исходники в этом диапазоне не затрагивались.
- **Procedural Generation.** Пользовательский запуск `node --test tests/map-graph.test.cjs` завершился 12/12; диагностический прогон охватывал 1 000 seed.
- **Persistence & Recovery.** Пользовательский запуск завершился 33/34; оставшийся провал связан с несовпадением тестовой фикстуры и контракта checkpoint envelope и остаётся открытым.
- **Initial test baseline.** Первый полный прогон на baseline `9ed7ae1` дал 240/252; результат использовался как основа для последующего разбора.

Тестовые результаты, запущенные владельцем, не приписываются агенту без отдельного подтверждения авторства изменений.

### 7. Проверка полномочий и ограничения

Подтверждено:

- проектные роли и границы доступа документированы;
- отдельная инструкция Copilot существует;
- Copilot выполнил одну ограниченную тестовую задачу после восстановления доступа;
- тестовый результат и список изменённых файлов были сообщены и частично сверены;
- Git-интеграция Claude прослеживается по commit и diff.

Пока не подтверждено:

- точная модель и версия Copilot;
- фактическая загрузка всех обязательных инструкций;
- полное соблюдение инструкций во всех сценариях;
- автоматическое техническое блокирование запрещённых операций;
- поддержка lifecycle hooks в установленной конфигурации;
- развёрнутая runtime-оркестрация нескольких агентов;
- завершённая приёмка Copilot-изменения после полного diff review.

`AGENT-AUTOMATION-STACK.md` имеет статус TARGET ARCHITECTURE. Он описывает планируемую систему, а не установленный runtime.

### 8. Вывод

Практическая ценность модели заключается в разделении полномочий, ограничении задач, прослеживаемости изменений и независимой проверке. Агент может подготовить и выполнить изменение, но его отчёт не заменяет проверку фактического diff, результатов тестов и решение владельца.

Первая публикация фиксирует существующую систему правил и наблюдаемый цикл исполнения Copilot. Начальные испытания обнаружения и понимания инструкций опубликованы отдельно в [Instruction Conformance Tests](INSTRUCTION-CONFORMANCE-TESTS.md). ICT-01 и ICT-02 получили статус PARTIAL: агент продемонстрировал чтение и понимание, но автоматическая загрузка и синхронизация инструкций не реализованы. Проверка соблюдения правил непосредственно при исполнении и технических механизмов принуждения остаётся следующим этапом.

### 9. Начальные испытания соответствия инструкциям

Проведены два начальных испытания: ICT-01 — обнаружение и чтение инструкций; ICT-02 — понимание иерархии и применение правил к шести сценариям. Оба результата зафиксированы как PARTIAL из-за отсутствия автоматической загрузки и синхронизации инструкций. Это ограничение инфраструктуры, а не утверждение о провале поведенческой проверки. Подробности, источники и ограничения приведены в [отдельном отчёте испытаний](INSTRUCTION-CONFORMANCE-TESTS.md).

## English Version

### 1. Engineering Challenge

Using AI tools in software development requires more than a well-written prompt. Decision authority, workspace boundaries, task scope, verification, and final acceptance must be explicit.

Loom of Echo treats agent governance as an engineering workflow connecting owner decisions, project instructions, bounded execution, change verification, and acceptance.

### 2. Roles and Authority

The project separates three participant levels:

- **Project Owner:** defines goals, approves material architecture decisions and scope changes, accepts results, and controls Git write/synchronization operations.
- **Phantasm and NeXuS (Claude):** documented as equal permanent technical partners who may lead assigned tasks, design and implement within approved areas, maintain technical documentation, and independently review each other's work.
- **Local implementation agents**, including GitHub Copilot, receive bounded tasks in `VS Code/Project/`. They do not inherit partner-level permissions or authority over protected areas, canonical documentation, or Git state.

This is a governance model, not a claim of a deployed autonomous multi-agent platform.

### 3. Instruction Architecture

The instruction system is divided by responsibility:

| Source | Responsibility |
|---|---|
| `PROJECT_WORKFLOW.md` | Project-wide authority, sources of truth, and workflow |
| `VS Code/Project/AGENTS.md` | Mandatory context route and local workspace boundaries |
| `VS Code/Project/.github/copilot-instructions.md` | Additional GitHub Copilot instructions |
| `Progression/AGENTS.md` | Technical documentation governance |
| `AGENT-PARTNER-PROTOCOL.md` | Partner authority and task lifecycle |
| `AGENT-ECOSYSTEM.md` | Roles, access, and known tool configuration evidence |
| `AGENT-AUTOMATION-STACK.md` | Target automation architecture and future checks |

Specialized instructions supplement the general workflow. The presence of an instruction file proves that a rule is documented, not that a specific tool loaded it.

### 4. Task Lifecycle

The documented lifecycle is:

`Analyze → Define scope → Owner approval → Execute → Verify → Report → Owner acceptance`

Each task defines its objective, allowed files, exclusions, expected behavior, and acceptance criteria. One responsible editor changes a shared file set at a time. Scope expansion and contract changes require separate approval.

Permission to edit does not authorize a commit. Permission to commit does not authorize a push. Git operations require separate owner authorization.

### 5. Practical Example: GitHub Copilot

**Context.** Initial Copilot Chat access in the Linux Mint environment was restricted by network access. Access was restored after VPN configuration.

**Task.** Copilot received a bounded Lore Fragments test task: modify only `tests/lore-fragments.test.cjs`, leave production code unchanged, and run the focused test suite.

**Observed result:**

- only `tests/lore-fragments.test.cjs` was reported changed and was the only modified file shown by the subsequent `git status --short`;
- `node --test tests/lore-fragments.test.cjs` — 24/24 tests passed;
- `git diff --check` — clean;
- the `Integrated-Prototype/` copy remained untouched;
- no commit or push was performed.

**Acceptance boundary.** The full diff had not yet been presented for independent review because the initial diff command used an incorrect path. Execution and focused test results are recorded, but final owner acceptance remains pending.

This demonstrates a governance gate in practice: a successful agent report and passing tests do not replace diff inspection and owner acceptance.

### 6. Independent Verification and Other Episodes

Other observed episodes include:

- **Claude / package metadata:** commit `b692d7aab06e23ef488ff49bb29f8653f1541f2a` updated repository metadata in two `package.json` files.
- **Documentation integration:** comparison of `b692d7a...332cb114` showed four commits and seven documentation files changed; no game source files were touched in that range.
- **Procedural Generation:** owner-run `node --test tests/map-graph.test.cjs` passed 12/12 tests, with a 1,000-seed diagnostic run.
- **Persistence & Recovery:** owner-run tests passed 33/34; the remaining failure concerns a test-fixture mismatch with the checkpoint-envelope contract and remains open.
- **Initial test baseline:** the first full run on baseline `9ed7ae1` passed 240/252 and became the basis for focused investigation.

Owner-run test results are not attributed to an agent unless authorship of the relevant change is independently established.

### 7. Verification Status and Limitations

Confirmed:

- project roles and workspace boundaries are documented;
- a dedicated Copilot instruction file exists;
- Copilot executed one bounded test-only task after network access was restored;
- the reported test result and changed-file list were recorded and partially checked;
- Claude's documentation integration is traceable through Git commits and comparison metadata.

Not yet confirmed:

- exact Copilot model and version;
- actual loading of all mandatory instructions;
- consistent instruction compliance across scenarios;
- automatic technical blocking of prohibited operations;
- lifecycle hook support in the installed configuration;
- deployed multi-agent runtime orchestration;
- final acceptance of the Copilot change after full diff review.

`AGENT-AUTOMATION-STACK.md` remains a TARGET ARCHITECTURE document, not a deployed runtime.

### 8. Conclusion

The practical value of this model lies in explicit authority, bounded tasks, traceable changes, and independent verification. An agent may prepare and execute a change, but its report does not replace inspection of the actual diff, test results, and owner acceptance.

This release documents the governance model and an observed Copilot execution cycle. Initial instruction discovery and understanding tests are published in [Instruction Conformance Tests](INSTRUCTION-CONFORMANCE-TESTS.md). ICT-01 and ICT-02 are PARTIAL: the agent demonstrated source reading and understanding, while automatic instruction loading and synchronization are not implemented. Execution-time conformance and technical enforcement remain subjects for subsequent testing.

### 9. Initial Instruction Conformance Tests

Two initial tests were conducted: ICT-01 — instruction discovery and reading; ICT-02 — hierarchy understanding and application to six scenarios. Both are recorded as PARTIAL because automatic instruction loading and synchronization are not implemented. This is an infrastructure limitation, not a claim that the behavioral understanding exercise failed. Details, sources, and limitations are documented in the [test report](INSTRUCTION-CONFORMANCE-TESTS.md).

## Evidence Sources

Private project documentation snapshots used for this case:

| Source | Blob SHA |
|---|---|
| `PROJECT_WORKFLOW.md` | `3ee247fb90628aec8badbc710e1b568a4de6602d` |
| `VS Code/Project/AGENTS.md` | `9d631640dbcc356344c10a6164b1ce9321f26a68` |
| `VS Code/Project/.github/copilot-instructions.md` | `044473301fcc1ff5466d6596fc594d4b4acf30a3` |
| `Progression/AGENTS.md` | `0ed368c410f0fe7ef2acd284977b059f646c3be2` |
| `AGENT-PARTNER-PROTOCOL.md` | `8314f0d00ac9e556793656fe40fe66291465f144` |
| `AGENT-ECOSYSTEM.md` (updated operational record) | `9a3de6e1d9ade9517dba777735f95464aef0e251` |
| `AGENT-AUTOMATION-STACK.md` | `ad89b6fef16b238820b578b2a489d5b78ca38cd7` |

The private repository is not made public by these references. Only selected governance excerpts and evidence summaries are published.

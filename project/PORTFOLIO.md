# Loom of Echo — Engineering Portfolio

**Project:** Loom of Echo  
**Author:** ExeteoS  
**Role:** Project Owner · Game & Systems Designer · AI-assisted Development Lead  
**Project type:** Independent game development  
**Current artifact:** Browser-based playable prototype  
**Portfolio:** [The Unwoven Weave](https://github.com/ExeteoS/The-Unwoven-Weave)

## Русская версия

### 1. О проекте

Loom of Echo — независимый игровой проект, направленный на создание исследовательского игрового опыта с развитием персонажа, тактическими столкновениями и последовательными экспедициями в изменяющейся игровой среде.

Проект объединяет элементы RPG, MUD, roguelite и систем стратегической подготовки. Его долгосрочная концепция предполагает развитие связанного игрового мира, в котором индивидуальные экспедиции становятся частью более масштабного опыта.

Текущий результат — работающий браузерный прототип, используемый для разработки, проверки и интеграции игровых систем.

### 2. Моя роль и зона ответственности

Я выступаю владельцем проекта и отвечаю за перевод концепции в конкретную систему требований, решений и проверяемых результатов.

Основные направления работы:

- формирование концепции и игрового дизайна;
- системное проектирование игровых механик;
- декомпозиция требований на ограниченные технические задачи;
- определение ответственности и границ взаимодействия подсистем;
- организация AI-assisted разработки;
- подготовка инструкций, контекста и контрактов для AI-агентов;
- координация работы технических партнёров;
- проверка реализации, анализ результатов тестирования и приёмка изменений;
- поддержание документации в соответствии с фактическим состоянием проекта.

### 3. Инженерный подход

Разработка ведётся итеративно, с контролем области изменений и проверкой результата каждого этапа.

Основной рабочий цикл:

1. Анализ требований и текущего состояния.
2. Определение технического контракта и границ задачи.
3. Согласование решения.
4. Реализация ограниченного объёма изменений.
5. Проверка тестами и анализ diff.
6. Независимая оценка результата.
7. Приёмка и документирование.

Ключевые принципы:

- одна ограниченная задача — один технический контракт;
- явное владение состоянием и ответственность подсистем;
- минимально достаточная реализация;
- отсутствие необоснованных абстракций;
- проверка результата вместо доверия к отчётам;
- сохранение связи между требованиями, реализацией и документацией.

### 4. AI-assisted Software Development

AI-инструменты используются как участники инженерного процесса, а не как замена техническому проектированию и контролю качества.

Практика включает:

- подготовку специализированных инструкций и контекста;
- распределение задач по ролям;
- декомпозицию сложных требований;
- координацию нескольких AI-партнёров;
- контроль границ доступа и разрешений;
- проверку изменений и результатов;
- независимую оценку выполненной работы.

В проекте документирована модель взаимодействия владельца проекта и технических AI-партнёров Phantasm и NeXuS.

Владелец сохраняет окончательное решение по архитектуре, приёмке и Git-операциям.

Это практический AI-assisted development workflow. Он не заявляется как автономная multi-agent платформа.

### 5. Инженерные направления

| Направление | Содержание | Состояние |
|---|---|---|
| Procedural Generation | Генерация исследовательской структуры и проверка связности | Реализована основа |
| Character Initialization & State Ownership | Создание постоянного профиля, начальные атрибуты и границы Character/Run | Реализована основа; полный цикл не завершён, проверка после публикации ожидается |
| Persistence & Recovery | Сохранение состояния и восстановление экспедиции | Реализована основа, остаются ограничения |
| Combat System | Тактические столкновения и обработка боевых состояний | Частичная реализация |
| AI Agent Workflow | Инструкции, роли, декомпозиция, контроль работы AI-партнёров и испытания соответствия | Документированный и применяемый процесс; одна ограниченная задача Copilot выполнена, приёмка diff ожидается; ICT-01/02 проведены со статусом PARTIAL из-за отсутствия автоматической синхронизации инструкций |

Опубликованы четыре инженерных кейса: [Процедурная генерация: построение корректного графа маршрута](https://github.com/ExeteoS/The-Unwoven-Weave/blob/portfolio/engineering-cases/engineering/procedural-generation/README.md), [Сохранение и восстановление: непрерывность Expedition на основе контрольных точек](https://github.com/ExeteoS/The-Unwoven-Weave/blob/portfolio/engineering-cases/engineering/persistence-recovery/README.md) и [Управление и проверка AI-агентов](https://github.com/ExeteoS/The-Unwoven-Weave/blob/portfolio/engineering-cases/engineering/ai-agent-workflow/README.md), а также [Инициализация персонажа и владение состоянием](https://github.com/ExeteoS/The-Unwoven-Weave/blob/portfolio/engineering-cases/engineering/character-initialization/README.md). Кейс AI Agent Governance связывает проектные инструкции, реальные задачи Copilot и Claude, проверку изменений и ограничения текущей архитектуры. Кейс Character Initialization отдельно показывает проектирование постоянного профиля и незакрытые границы владения Character/Run. Дополнительно опубликованы [начальные испытания обнаружения и понимания инструкций](https://github.com/ExeteoS/The-Unwoven-Weave/blob/portfolio/engineering-cases/engineering/ai-agent-workflow/INSTRUCTION-CONFORMANCE-TESTS.md): автоматическая загрузка и синхронизация пока не реализованы.

### 6. Проверка и качество

Для проекта применяется автоматизированное тестирование игровых систем и интеграционных сценариев.

В одном из зафиксированных прогонов на версии `9ed7ae1` было получено:

- 252 теста;
- 240 успешных;
- 12 неуспешных;
- 0 пропущенных.

Это исторический результат конкретного прогона, а не показатель готовности проекта. Известные ошибки и ограничения учитываются при подготовке инженерных кейсов.

### 7. Текущие ограничения

Loom of Echo находится на стадии развития браузерного прототипа.

Не следует считать реализованными:

- полноценную многопользовательскую инфраструктуру;
- постоянный общий игровой мир;
- завершённую многоуровневую систему Depth;
- окончательную версию игрового баланса;
- полностью интегрированный Combat Lifecycle;
- автономную платформу оркестрации AI-агентов.

Публичные материалы не раскрывают закрытый исходный код, внутренние формулы, точные правила баланса и конфиденциальные элементы игрового мира.

### 8. Что демонстрирует этот проект

Loom of Echo демонстрирует практическую работу на пересечении:

- Software Development;
- AI-assisted Development;
- AI Agent Engineering;
- Game Systems Design;
- System Architecture;
- Requirements Engineering;
- Software Testing and Verification;
- Technical Documentation.

Главная ценность кейса — не только работающий прототип, но и прослеживаемый инженерный процесс: от концепции и требований до реализации, проверки и документирования решений.

### Материалы

- [Обзор проекта](ABOUT.md)
- [Концепция игры](CONCEPT.md)
- [Обзор архитектуры](ARCHITECTURE.md)
- [Текущее состояние](STATUS.md)
- [Игровой процесс](GAMEPLAY.md)
- [Дорожная карта](ROADMAP.md)
- [Инженерные кейсы](https://github.com/ExeteoS/The-Unwoven-Weave/blob/portfolio/engineering-cases/engineering/README.md)
- [Репозиторий портфолио](https://github.com/ExeteoS/The-Unwoven-Weave)

---

## English Version

### 1. Project Overview

Loom of Echo is an independent game-development project focused on exploration, character progression, tactical encounters, and expedition-based gameplay in an evolving game environment.

The project combines elements of RPGs, MUDs, roguelites, and strategic preparation systems. Its long-term direction is a connected game world in which individual expeditions contribute to a broader experience.

The current artifact is a playable browser-based prototype used to develop, validate, and integrate gameplay systems.

### 2. Role and Responsibilities

I act as the project owner and lead the process of translating the original concept into concrete requirements, engineering decisions, and verifiable outcomes.

My responsibilities include:

- concept development and game design;
- gameplay system design;
- requirements analysis and task decomposition;
- defining subsystem responsibilities and boundaries;
- organizing AI-assisted development;
- preparing agent instructions, context, and task contracts;
- coordinating technical AI partners;
- reviewing implementation and test results;
- maintaining documentation aligned with the actual project state.

### 3. Engineering Approach

Development follows an iterative process with explicit scope control and validation at every stage.

The workflow:

1. Analyze requirements and current implementation.
2. Define the technical contract and task boundaries.
3. Agree on the proposed solution.
4. Implement a bounded change.
5. Validate through tests and diff review.
6. Independently assess the result.
7. Accept and document the outcome.

Core principles:

- one bounded task per technical contract;
- explicit state ownership and subsystem responsibilities;
- minimum sufficient implementation;
- avoiding unnecessary abstractions;
- evidence-based verification;
- traceability between requirements, implementation, and documentation.

### 4. AI-assisted Software Development

AI tools are integrated into the engineering workflow as technical collaborators, not as substitutes for system design or quality control.

The process includes:

- specialized instructions and context preparation;
- role-based task distribution;
- complex requirement decomposition;
- coordination of multiple AI partners;
- access and scope control;
- implementation review and validation;
- independent assessment of results.

The project documents a collaboration model involving the project owner and technical AI partners, Phantasm and NeXuS.

The project owner retains final authority over architecture, acceptance, and Git operations.

This represents a documented and applied AI-assisted development workflow, not a claim of an autonomous multi-agent platform.

### 5. Engineering Areas

| Area | Scope | Status |
|---|---|---|
| Procedural Generation | Exploration structure generation and graph validation | Foundation implemented |
| Character Lifecycle | Character creation and state management | Partially implemented |
| Persistence & Recovery | State persistence and expedition recovery | Foundation implemented, limitations remain |
| Combat System | Tactical encounters and combat-state handling | Partially implemented |
| AI Agent Workflow | Instructions, roles, decomposition, AI collaboration control, and conformance testing | Documented and applied; one bounded Copilot task executed, diff acceptance pending; ICT-01/02 conducted as PARTIAL because automatic instruction synchronization is not implemented |

Four engineering cases are now published: [Procedural Generation: Building a Valid Route Graph](https://github.com/ExeteoS/The-Unwoven-Weave/blob/portfolio/engineering-cases/engineering/procedural-generation/README.md), [Persistence & Recovery: Checkpoint-Based Expedition Continuity](https://github.com/ExeteoS/The-Unwoven-Weave/blob/portfolio/engineering-cases/engineering/persistence-recovery/README.md), and [AI Agent Governance & Verification](https://github.com/ExeteoS/The-Unwoven-Weave/blob/portfolio/engineering-cases/engineering/ai-agent-workflow/README.md), plus [Character Initialization & State Ownership](https://github.com/ExeteoS/The-Unwoven-Weave/blob/portfolio/engineering-cases/engineering/character-initialization/README.md). The AI Agent Governance case connects project instructions, observed Copilot and Claude tasks, change verification, and current architecture limitations. The Character Initialization case documents the persistent profile foundation and unresolved Character/Run ownership boundaries. Initial [instruction discovery and understanding tests](https://github.com/ExeteoS/The-Unwoven-Weave/blob/portfolio/engineering-cases/engineering/ai-agent-workflow/INSTRUCTION-CONFORMANCE-TESTS.md) are also published; automatic instruction loading and synchronization remain unimplemented.

### 6. Verification and Quality

Automated tests are used to validate gameplay systems and integration scenarios.

One recorded test run on baseline `9ed7ae1` produced:

- 252 tests;
- 240 passed;
- 12 failed;
- 0 skipped.

This is a historical result from a specific test run, not a measure of overall project completion. Known failures and limitations are included in the engineering evidence.

### 7. Current Limitations

Loom of Echo is still in the browser-prototype development stage.

The following should not be considered implemented:

- full multiplayer infrastructure;
- a persistent shared world;
- a complete multi-level Depth system;
- final gameplay balance;
- a fully integrated Combat Lifecycle;
- an autonomous AI-agent orchestration platform.

Public materials exclude private source code, internal formulas, detailed balance rules, and confidential worldbuilding content.

### 8. What This Project Demonstrates

Loom of Echo demonstrates practical work across:

- Software Development;
- AI-assisted Development;
- AI Agent Engineering;
- Game Systems Design;
- System Architecture;
- Requirements Engineering;
- Software Testing and Verification;
- Technical Documentation.

The main value of this case is not only the playable prototype, but also the traceable engineering process connecting concept, requirements, implementation, validation, and documented decisions.

### Materials

- [Project Overview](ABOUT.md)
- [Game Concept](CONCEPT.md)
- [Architecture Overview](ARCHITECTURE.md)
- [Current Status](STATUS.md)
- [Gameplay Overview](GAMEPLAY.md)
- [Development Roadmap](ROADMAP.md)
- [Engineering Cases](https://github.com/ExeteoS/The-Unwoven-Weave/blob/portfolio/engineering-cases/engineering/README.md)
- [Portfolio Repository](https://github.com/ExeteoS/The-Unwoven-Weave)

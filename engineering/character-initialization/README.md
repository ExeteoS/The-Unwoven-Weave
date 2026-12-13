# Character Initialization & State Ownership
# Инициализация персонажа и владение состоянием

**Case ID:** LOE-CHAR-001  
**Area:** Character Model · Profile Creation · State Ownership  
**Project:** Loom of Echo  
**Role:** Project Owner · Game & Systems Designer · AI-assisted Development Lead  
**Status:** Implemented foundation · lifecycle incomplete · post-publication verification pending

## Русская версия

### 1. Область кейса

Этот кейс рассматривает не полный жизненный цикл персонажа, а реализованную основу постоянного Character-профиля: модель данных, открытие экрана, создание профиля, начальное распределение атрибутов, отображение сохранённых данных и связь с колодами Run.

Полный Character Lifecycle не завершён. Класс, дальнейшая прогрессия, полноценное развитие навыков и согласование всех границ владения Character/Run остаются отдельными задачами.

### 2. Инженерная задача

Персонаж и текущая экспедиция имеют разные сроки жизни и ответственность:

- Character — постоянный профиль, который должен сохраняться между Run;
- Run — временное состояние текущей экспедиции;
- UI — представляет состояние и инициирует разрешённые действия, но не должен становиться самостоятельным владельцем данных.

Задача заключалась в создании устойчивой основы профиля и отделении его от сбрасываемого состояния Run, не заявляя, что все переходы и правила уже завершены.

### 3. Реализованная основа

Текущая реализация включает:

1. Модель `LOE.character` с полями профиля: имя, раса, пол, портрет, уровень, XP, атрибуты, экземпляры карт и список колод.
2. Флаг `characterCreated`, определяющий, существует ли подтверждённый профиль.
3. Экран Character, который показывает терминал создания при отсутствии подтверждённого профиля и профильный экран после создания.
4. Создание профиля после подтверждения игроком.
5. Начальные значения пяти атрибутов и распределение десяти дополнительных очков с проверкой бюджета.
6. Экспорт и импорт Character в рамках общего сохранения.
7. Адаптер между списком постоянных колод Character и активной колодой Run.

### 4. Пример реализации: выбор экрана по состоянию профиля

Фрагмент из `characterScreen.js`:

```js
if (!LOE.character || !LOE.character.characterCreated) {
    this._showCreationScreen();
} else {
    this._showProfileScreen();
}
```

UI не пытается определять готовность профиля по наличию имени или отдельного поля. Переход между терминалом создания и профилем зависит от явного состояния `characterCreated`.

### 5. Пример реализации: проверка начального распределения

Модель Character принимает значения пяти атрибутов и количество нераспределённых очков. Допустимое распределение проверяется относительно базового значения 5 и общего бюджета 10 очков. Если входные данные не проходят проверку, модель использует безопасное начальное распределение.

Это ограниченная проверка целостности данных при создании профиля. Она не является полной системой развития атрибутов или перераспределения очков после создания.

### 6. Разделение Character и Run: текущая граница

В модели уже различаются постоянный список колод Character и активные экземпляры карт в Run. `deckAdapter` предоставляет чтение активной колоды из `LOE.player.deck` и операции применения выбранной колоды к Run.

При этом текущая реализация адаптера также синхронизирует идентификаторы активной колоды Run обратно в запись `Character.decks`. Это расходится с уточнённым контрактом владения от 2026-12-04, согласно которому изменения активной колоды Run не должны автоматически менять постоянную коллекцию колод Character.

Следовательно, разделение моделей уже присутствует, но граница владения колодами ещё не приведена в полное соответствие принятому контракту. Этот факт не скрывается и включён в дальнейшие задачи.

### 7. Что реализовано, частично и запланировано

| Область | Состояние | Комментарий |
|---|---|---|
| Модель Character | IMPLEMENTED FOUNDATION | Постоянная модель и экспорт/импорт существуют |
| Терминал первого создания | IMPLEMENTED | Открывается при отсутствии подтверждённого профиля |
| Подтверждение создания | IMPLEMENTED | Создаёт профиль и начальные данные |
| Начальное распределение атрибутов | IMPLEMENTED IN SOURCE | Бюджет проверяется моделью; актуальный тестовый прогон ожидает выполнения |
| Повторное открытие профиля | IMPLEMENTED IN SOURCE | Выводится профильный экран, а не терминал создания |
| Разделение Character и Run | PARTIAL | Логические домены разделены, отдельные границы владения требуют исправления |
| Владение постоянными и активными колодами | PARTIAL | Адаптер пока синхронизирует Run deck обратно в Character |
| Идентичность профиля до подтверждения | CONTRACT GAP | Код создаёт ID/дату до подтверждения, хотя принятый контракт требует назначать их при создании |
| Класс и инициализация класса | DESIGN ONLY | Уровень 10 принят как будущий gate; реализация отсутствует |
| Полная прогрессия атрибутов и навыков | DESIGN / PARTIAL | Есть отдельные правила и заготовки, но нет полного игрового цикла |
| Полный Character Lifecycle | NOT COMPLETE | Не заявляется как реализованный |

### 8. Принятые решения и дальнейшее развитие

Зафиксированные проектные решения определяют, что:

- имя до создания профиля является временным состоянием Player;
- постоянный профиль возникает только после подтверждения в терминале Character;
- `characterId` и `createdAt` должны назначаться при подтверждении создания;
- постоянные колоды Character и активная колода Run имеют разные роли;
- Reinitialization возвращает Character к неинициализированному состоянию.

Следующие инженерные задачи:

1. Привести назначение `characterId` и `createdAt` в соответствие с контрактом подтверждённого создания.
2. Разделить синхронизацию активной колоды Run и постоянной коллекции Character.
3. Согласовать импорт/восстановление профиля с правилами идентичности и временного имени.
4. Выполнить целевые тесты на создание, повторное открытие, экспорт/импорт и Reinitialization.
5. После стабилизации базового контракта продолжить проектирование и реализацию прогрессии, класса и навыков.

### 9. Проверка и границы доказательств

В исходном репозитории существуют целевые тесты в `character-deck-system.test.cjs` и `persistence-reinitialization.test.cjs`. Они содержат сценарии создания профиля, экспорта/импорта, терминала создания, распределения атрибутов и сброса профиля.

**После публикации этого кейса запланирован отдельный тестовый этап.** В рамках подготовки данной версии тесты не запускались. Поэтому этот документ фиксирует наличие тестовых сценариев в исходниках, но не заявляет актуальный успешный прогон.

Не проводились в рамках этой публикации: полный прогон Character-сценариев, ручная проверка браузерного интерфейса, проверка восстановления на реальном сохранении и проверка полного цикла Character.

### 10. Источники реализации

Исходный репозиторий Loom of Echo закрыт. Публикуются только небольшие безопасные фрагменты и ссылки на конкретные снимки файлов.

| Материал | Путь в исходном репозитории | Blob SHA |
|---|---|---|
| Модель Character | `VS Code/Project/js/data/character.js` | `03f32b234324c03b7e0748c16a82faf85bb4c892` |
| Экран Character | `VS Code/Project/js/ui/screens/characterScreen.js` | `fe420ee512185542a8e17beaacf9417e599b96d7` |
| Адаптер колод | `VS Code/Project/js/ui/deckAdapter.js` | `b169f05f705ef64f5cc7db3b4a3ce2d30bfd9596` |
| Тесты Character/deck | `VS Code/Project/tests/character-deck-system.test.cjs` | `b39423618bbc5e49e0db29bf9db0a29a6e7505fc` |
| Тесты Reinitialization | `VS Code/Project/tests/persistence-reinitialization.test.cjs` | `274c0fe96826b408a4f114c0f000fc5ce69b417f` |
| Контракт инициализации | `Progression/Systems/Character/CHARACTER-INITIALIZATION.md` | `ee4edb6baed8649ff95862856439d5c3637677d1` |
| Спецификация атрибутов | `Progression/Systems/Character/CHARACTER-ATTRIBUTES.md` | `8b8058cf593393d13bcb34187a9027e4f4defa62` |
| Спецификация прогрессии | `Progression/Systems/Character/CHARACTER-PROGRESSION.md` | `b0dbe196dce2a1c7949076fcce6d0ba3b7a76b2a` |

**Source baseline:** `Integration` · `5e816568a1e939e774e1f4f9d4968b3cbfd90cae`  
**Source baseline date:** 2026-12-13  
**Verification status:** source snapshots inspected; post-publication tests pending.

---

## English Version

### 1. Case Scope

This case does not claim a complete Character Lifecycle. It documents the implemented foundation of the persistent Character profile: the data model, screen selection, profile creation, initial attribute allocation, saved-profile display, and the connection between Character decks and the active Run deck.

The full lifecycle remains incomplete. Class initialization, further progression, full skills development, and several Character/Run ownership boundaries remain future engineering work.

### 2. Engineering Problem

The persistent character profile and the current expedition have different lifetimes and responsibilities:

- Character is the persistent profile that should survive between Runs;
- Run is the temporary state of the current expedition;
- UI presents state and initiates permitted actions, but should not become an independent owner of the data.

The goal was to establish a persistent profile foundation separate from resettable Run state without claiming that every transition and rule is complete.

### 3. Implemented Foundation

The current implementation includes:

1. The `LOE.character` model with profile fields: name, race, gender, portrait, level, XP, attributes, card instances, and deck records.
2. The `characterCreated` flag indicating whether a confirmed profile exists.
3. A Character screen that displays the creation terminal when no confirmed profile exists and the profile view after creation.
4. Profile creation after player confirmation.
5. Five initial attributes and allocation of ten additional points with budget validation.
6. Character export/import as part of the overall save.
7. An adapter connecting the persistent Character deck list with the active Run deck.

### 4. Implementation Example: State-Driven Screen Selection

Excerpt from `characterScreen.js`:

```js
if (!LOE.character || !LOE.character.characterCreated) {
    this._showCreationScreen();
} else {
    this._showProfileScreen();
}
```

The UI does not infer profile readiness from a name or an isolated field. The choice between the creation terminal and profile view depends on the explicit `characterCreated` state.

### 5. Implementation Example: Initial Allocation Validation

The Character model receives the five attribute values and the number of unspent points. It validates the allocation against the base value of 5 and the total budget of 10 points. If the input is invalid, the model falls back to the safe initial allocation.

This is a bounded data-integrity check during profile creation, not a complete attribute-development or post-creation redistribution system.

### 6. Character and Run: Current Boundary

The model already distinguishes the persistent Character deck list from active card instances in the Run. `deckAdapter` provides access to the active deck through `LOE.player.deck` and operations for applying a selected deck to the Run.

However, the current adapter also synchronizes active Run deck identifiers back into the `Character.decks` record. This conflicts with the refined ownership contract dated 2026-12-04, under which changes to the active Run deck must not automatically modify the persistent Character deck collection.

The models are logically separated, but the deck-ownership boundary does not yet fully comply with the accepted contract. This gap is explicitly documented as future work.

### 7. Implemented, Partial, and Planned Scope

| Area | Status | Notes |
|---|---|---|
| Character model | IMPLEMENTED FOUNDATION | Persistent model and export/import exist |
| First-creation terminal | IMPLEMENTED | Opens when no confirmed profile exists |
| Creation confirmation | IMPLEMENTED | Creates the profile and initial data |
| Initial attribute allocation | IMPLEMENTED IN SOURCE | Model validates the budget; current test execution is pending |
| Reopening the profile | IMPLEMENTED IN SOURCE | Profile view is shown instead of the creation terminal |
| Character/Run separation | PARTIAL | Logical domains are separated; some ownership boundaries require correction |
| Persistent and active deck ownership | PARTIAL | The adapter still synchronizes the Run deck back into Character |
| Profile identity before confirmation | CONTRACT GAP | Code creates an ID/timestamp before confirmation, while the accepted contract requires assignment at creation |
| Class and class initialization | DESIGN ONLY | Level 10 is an accepted future gate; no implementation exists |
| Full attributes and skills progression | DESIGN / PARTIAL | Some rules and scaffolding exist, but no complete gameplay lifecycle |
| Complete Character Lifecycle | NOT COMPLETE | Not claimed as implemented |

### 8. Accepted Decisions and Further Development

Recorded project decisions establish that:

- the name before profile creation is temporary Player state;
- the persistent profile exists only after confirmation in the Character terminal;
- `characterId` and `createdAt` should be assigned on confirmed creation;
- persistent Character decks and the active Run deck have different responsibilities;
- Reinitialization returns Character to an uninitialized state.

Next engineering tasks:

1. Align `characterId` and `createdAt` assignment with the confirmed-creation contract.
2. Separate active Run deck synchronization from the persistent Character deck collection.
3. Align import/recovery with profile identity and temporary-name rules.
4. Run targeted tests for creation, reopening, export/import, and Reinitialization.
5. Continue class, skills, and progression design after the core ownership contract is stable.

### 9. Verification and Evidence Boundaries

The private source repository contains focused tests in `character-deck-system.test.cjs` and `persistence-reinitialization.test.cjs`. They include scenarios for profile creation, export/import, the creation terminal, attribute allocation, and profile reset.

**A separate testing stage is planned after this publication.** Tests were not executed while preparing this version. This document therefore records the presence of test scenarios in source, not a current passing test run.

Not performed as part of this publication: full Character scenario execution, manual browser UI verification, restoration against a real save, or end-to-end Character lifecycle validation.

### 10. Implementation Sources

The Loom of Echo source repository is private. Only small, reviewed excerpts and references to exact file snapshots are published.

| Material | Source repository path | Blob SHA |
|---|---|---|
| Character model | `VS Code/Project/js/data/character.js` | `03f32b234324c03b7e0748c16a82faf85bb4c892` |
| Character screen | `VS Code/Project/js/ui/screens/characterScreen.js` | `fe420ee512185542a8e17beaacf9417e599b96d7` |
| Deck adapter | `VS Code/Project/js/ui/deckAdapter.js` | `b169f05f705ef64f5cc7db3b4a3ce2d30bfd9596` |
| Character/deck tests | `VS Code/Project/tests/character-deck-system.test.cjs` | `b39423618bbc5e49e0db29bf9db0a29a6e7505fc` |
| Reinitialization tests | `VS Code/Project/tests/persistence-reinitialization.test.cjs` | `274c0fe96826b408a4f114c0f000fc5ce69b417f` |
| Initialization contract | `Progression/Systems/Character/CHARACTER-INITIALIZATION.md` | `ee4edb6baed8649ff95862856439d5c3637677d1` |
| Attribute specification | `Progression/Systems/Character/CHARACTER-ATTRIBUTES.md` | `8b8058cf593393d13bcb34187a9027e4f4defa62` |
| Progression specification | `Progression/Systems/Character/CHARACTER-PROGRESSION.md` | `b0dbe196dce2a1c7949076fcce6d0ba3b7a76b2a` |

**Source baseline:** `Integration` · `5e816568a1e939e774e1f4f9d4968b3cbfd90cae`  
**Source baseline date:** 2026-12-13  
**Verification status:** source snapshots inspected; post-publication tests pending.


## Related engineering cases / Связанные инженерные кейсы

- [Persistence & Recovery](../persistence-recovery/README.md) — profile persistence, export/import, and recovery boundaries.
- [Procedural Generation](../procedural-generation/README.md) — an example of a separate subsystem with focused implementation and test evidence.
- [AI Agent Governance & Verification](../ai-agent-workflow/README.md) — the bounded AI-assisted workflow used to organize implementation, documentation, and review.

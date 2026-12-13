# Character Initialization & State Ownership — Evidence Registry
# Реестр доказательств

**Case ID:** LOE-CHAR-001  
**Revision:** 1.0  
**Source branch:** `Integration`  
**Source baseline:** `5e816568a1e939e774e1f4f9d4968b3cbfd90cae`  
**Publication status:** Initial public evidence release  
**Verification status:** POST-PUBLICATION TESTING PENDING

## 1. Evidence policy

This registry separates observed source behavior, accepted project decisions, existing test definitions, and work that remains unverified. A source excerpt proves that code exists in the referenced snapshot; it does not prove that the behavior passes at runtime.

Этот реестр разделяет фактическое состояние исходников, принятые проектные решения, существующие определения тестов и то, что ещё не проверено. Наличие кода не считается доказательством успешного выполнения сценария.

## 2. Evidence items

| ID | Claim | Evidence | Status | Limitation / next action |
|---|---|---|---|---|
| CH-01 | Persistent Character model exists | `js/data/character.js`, blob `03f32b2...` | SOURCE CONFIRMED | Runtime test pending |
| CH-02 | Character creation state is explicit | `characterCreated` in model and screen branch | SOURCE CONFIRMED | Test current HEAD |
| CH-03 | Creation terminal is selected when profile is not confirmed | `characterScreen.js`, blob `fe420ee...` | SOURCE CONFIRMED | Browser/UI verification pending |
| CH-04 | Confirmed creation stores identity, profile fields and initial state | `character.create()` in `character.js` | SOURCE CONFIRMED | Test invalid and valid input paths |
| CH-05 | Initial attribute allocation is bounded by ten points above baseline | Model validation and UI allocation controls | SOURCE CONFIRMED | Execute allocation tests; test edge cases |
| CH-06 | Character profile supports export/import | `character.export()` / `character.import()` | SOURCE CONFIRMED | Execute round-trip and legacy-save tests |
| CH-07 | Character deck list and active Run deck are represented separately | `character.js`, `deckAdapter.js` | PARTIAL | Adapter still writes Run deck IDs back to Character |
| CH-08 | Profile identity is assigned only on confirmed creation | Accepted initialization contract vs current model `init()` / `createNew()` / `import()` | CONTRACT GAP | Correct implementation and migration behavior |
| CH-09 | Reinitialization returns profile to uninitialized state | `createNew()`, Reinitialization tests | SOURCE + TEST DEFINITIONS | Execute tests on current HEAD |
| CH-10 | Class initialization is implemented | No current class field/action/gate in Character model | NOT IMPLEMENTED | Future feature; level-10 gate is design decision |
| CH-11 | Complete Character Lifecycle is implemented | Scope review of current model and design docs | NOT COMPLETE | Do not claim completion |
| CH-12 | Focused tests currently pass on source baseline | Test files contain relevant cases; no run in this publication stage | NOT VERIFIED | Run after publication and attach exact output |

## 3. Key discrepancies

### CH-07 — Deck ownership

The accepted Character/Run contract says that permanent Character deck records and the active Run deck have different ownership. The current `deckAdapter.syncFromRunDeck()` copies active Run card IDs into the Character deck record. This is visible in the source snapshot and is a known contract gap, not an assumed future risk.

### CH-08 — Profile identity timing

The accepted initialization contract states that `characterId` and `createdAt` identify a confirmed profile and should be assigned on confirmation. The current model generates identity/time in `init()`; `createNew()` also generates a new ID while setting `characterCreated = false`; `import()` supplies identity/time fallbacks. This mismatch requires implementation and compatibility review.

### CH-10 — Class progression

The design records a class initialization gate at level 10 and later milestones, but the current Character model has no class field or class initialization action. This remains design-only.

## 4. Test inventory (not execution evidence)

| Test file | Existing coverage observed in source | Execution status |
|---|---|---|
| `tests/character-deck-system.test.cjs` | Model creation, export/import, initial attributes, deck adapter, screen registration, terminal and confirmation, attribute controls | NOT RUN IN THIS PUBLICATION STAGE |
| `tests/persistence-reinitialization.test.cjs` | Profile reset, no inheritance of old name, reset ordering, checkpoint behavior | NOT RUN IN THIS PUBLICATION STAGE |

No test count, pass rate, browser result, or full-suite result is claimed in this release.

## 5. Planned verification

1. Run `node --test tests/character-deck-system.test.cjs`.
2. Run `node --test tests/persistence-reinitialization.test.cjs`.
3. Review failures against the current contracts, not merely adjust assertions to match implementation.
4. Verify profile creation and reopening in the browser.
5. Verify Character export/import and profile-only restoration.
6. Verify Reinitialization returns to the expected uninitialized state.
7. Record exact command output and current commit SHA.
8. Update this registry and the public case only after results are available.

## 6. Source provenance

| Source | Blob SHA |
|---|---|
| Character model | `03f32b234324c03b7e0748c16a82faf85bb4c892` |
| Character screen | `fe420ee512185542a8e17beaacf9417e599b96d7` |
| Deck adapter | `b169f05f705ef64f5cc7db3b4a3ce2d30bfd9596` |
| Character/deck tests | `b39423618bbc5e49e0db29bf9db0a29a6e7505fc` |
| Reinitialization tests | `274c0fe96826b408a4f114c0f000fc5ce69b417f` |
| Character initialization contract | `ee4edb6baed8649ff95862856439d5c3637677d1` |
| Attribute specification | `8b8058cf593393d13bcb34187a9027e4f4defa62` |
| Progression specification | `b0dbe196dce2a1c7949076fcce6d0ba3b7a76b2a` |

The private source repository remains private. The public case contains only selected excerpts and evidence summaries.

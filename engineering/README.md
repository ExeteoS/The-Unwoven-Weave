# Engineering Cases
# Инженерные кейсы

This section documents selected engineering work from Loom of Echo. Each case connects a concrete problem to a technical decision, implementation evidence, verification results, and known limitations.

Этот раздел содержит отобранные инженерные кейсы Loom of Echo. Каждый кейс связывает конкретную задачу с техническим решением, примерами реализации, результатами проверки и известными ограничениями.

## Published cases / Опубликованные кейсы

- [Procedural Generation: Building a Valid Route Graph](procedural-generation/README.md) — generation pipeline, deterministic RNG streams, graph reachability validation, and focused test evidence.
  - [Процедурная генерация: построение корректного графа маршрута](procedural-generation/README.md) — pipeline генерации, независимые RNG-потоки, проверка связности и результаты тестирования.

- [Persistence & Recovery: Checkpoint-Based Expedition Continuity](persistence-recovery/README.md) — checkpoint lifecycle, safe action boundaries, Pass snapshot validation, recovery without regeneration, and focused verification with one known test failure tracked for refactoring.
  - [Сохранение и восстановление: непрерывность Expedition на основе контрольных точек](persistence-recovery/README.md) — жизненный цикл checkpoint, безопасные границы действий, проверка Pass snapshot, восстановление без повторной генерации и результаты фокусированных тестов.
  - [Evidence Registry / Реестр доказательств](persistence-recovery/EVIDENCE-REGISTRY.md) — claim-to-source mapping, test results, limitations, and case closure record.

- [Character Initialization & State Ownership](character-initialization/README.md) — persistent profile model, creation terminal, initial attribute allocation, Character/Run ownership boundaries, and explicit lifecycle gaps. Post-publication tests pending.
  - [Evidence Registry / Реестр доказательств](character-initialization/EVIDENCE-REGISTRY.md) — source provenance, contract discrepancies, existing test inventory, and planned verification.

- [AI Agent Governance & Verification](ai-agent-workflow/README.md) — agent roles, instruction hierarchy, bounded Copilot execution, independent verification and current limitations.
  - [Evidence Registry / Реестр доказательств](ai-agent-workflow/EVIDENCE-REGISTRY.md) — policy, observed execution, verification status and open conformance checks.
  - [Practical Cases / Практические случаи](ai-agent-workflow/PRACTICAL-CASES.md) — traceable development episodes plus initial instruction conformance exercises.
  - [Instruction Conformance Tests / Испытания соответствия инструкциям](ai-agent-workflow/INSTRUCTION-CONFORMANCE-TESTS.md) — ICT-01 discovery and ICT-02 understanding, both PARTIAL because automatic instruction synchronization is not implemented.

## Publication principles / Принципы публикации

- Only implemented behavior and observed verification results are presented as facts.
- Design-only, partial, and planned work must be labeled accordingly.
- Code excerpts are selected from the private source repository and are not a publication of the full game source.
- Every case records its source baseline and the scope of its verification.
- Known limitations are part of the case, not hidden behind a success summary.

- Факты отделяются от проектных решений, частичной реализации и планов.
- Фрагменты кода отбираются из закрытого исходного репозитория и не означают публикацию полного исходного кода игры.
- Каждый кейс содержит исходную версию и границы проведённой проверки.
- Известные ограничения указываются явно.


## Cross-case relationships / Связь инженерных кейсов

The engineering cases form a connected evidence set rather than independent project summaries:

| Case | Engineering question | Evidence contribution | Relationship |
|---|---|---|---|
| [Procedural Generation](procedural-generation/README.md) | Can generated route graphs satisfy structural and reachability constraints? | Real implementation excerpts, graph validation, deterministic seed testing, 1,000-seed diagnostics | Demonstrates system-level correctness criteria and repeatable technical verification. |
| [Persistence & Recovery](persistence-recovery/README.md) | Can an expedition be saved and restored without contradictory or regenerated state? | Checkpoint lifecycle, recovery validation, test evidence, one unresolved fixture/contract failure | Demonstrates state integrity, failure visibility, and honest partial verification. |
| [Character Initialization](character-initialization/README.md) | How is a persistent character profile created and separated from temporary Run state? | Character model, creation UI, initial allocation, deck ownership discrepancy, source-linked evidence registry | Demonstrates state ownership and lifecycle design while explicitly recording incomplete contracts. |
| [AI Agent Governance & Verification](ai-agent-workflow/README.md) | Can AI-assisted work be bounded, reviewed, and traced to instructions and evidence? | Role model, task permissions, Copilot/Claude episodes, ICT-01/02 instruction tests, open automation requirements | Describes the engineering process used to organize and verify work across the other technical areas. |

Together, the cases connect **implementation correctness**, **state and recovery integrity**, **persistent profile ownership**, and **governance of the AI-assisted engineering process**. The governance case does not claim that the other systems were implemented by autonomous agents; owner-run test results remain attributed to the owner where authorship is not established.

Вместе кейсы показывают взаимосвязанные уровни: **корректность реализации**, **целостность состояния и восстановления**, **владение постоянным профилем**, **управление AI-assisted инженерным процессом**. Кейс управления агентами не приписывает им разработку остальных систем: результаты тестов, выполненных владельцем, так и обозначены.

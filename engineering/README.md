# Engineering Cases
# Инженерные кейсы

This section documents selected engineering work from Loom of Echo. Each case connects a concrete problem to a technical decision, implementation evidence, verification results, and known limitations.

Этот раздел содержит отобранные инженерные кейсы Loom of Echo. Каждый кейс связывает конкретную задачу с техническим решением, примерами реализации, результатами проверки и известными ограничениями.

## Published cases / Опубликованные кейсы

- [Procedural Generation: Building a Valid Route Graph](procedural-generation/README.md) — generation pipeline, deterministic RNG streams, graph reachability validation, and focused test evidence.
  - [Процедурная генерация: построение корректного графа маршрута](procedural-generation/README.md) — pipeline генерации, независимые RNG-потоки, проверка связности и результаты тестирования.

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

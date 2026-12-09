# docs

Согласованное поведение TutorFlow. Общие правила — ../agents/AGENTS.md.

- Один BR на файл `modules/<модуль>/br-NNN.md`, один UC на файл в `use-cases/`; будущие области — в planned-business-rules.md. Формат — [templates](templates/). Сохраняй постоянные ID и смысл требований.
- Согласуй поведение с владельцем. Фиксируй гарантии, права, запреты и границы; не превращай открытый вопрос в утверждение. Статус реализации — в GitHub Project, история — в Git.
- Существенные архитектурные решения — в decisions/. Сохраняй существующие ADR; новый ADR нужен при реальной альтернативе и существенных последствиях.
- Проработка BR/UC — [requirements](.agents/skills/requirements/SKILL.md). Перед сдачей: `python3 scripts/check.py`. При интеграции проверь владельцев через `--backend-root ../backend`.

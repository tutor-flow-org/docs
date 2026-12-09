# TutorFlow — требования

- [product.md](product.md) — описание продукта и принципы сценариев.
- [use-cases](use-cases/) — пользовательские сценарии.
- [modules](modules/) — правила действующих модулей, один BR на файл.
- [planned-business-rules.md](planned-business-rules.md) — будущие области.
- [decisions](decisions/) — принятые архитектурные решения.
- [architecture.md](architecture.md) — целевой архитектурный стандарт и порядок перехода.
- [templates](templates/) — формы UC, BR и ADR.

Проверка документов: `python3 scripts/check.py`. Проверка соответствия владельцев модулей с соседним backend: `python3 scripts/check.py --backend-root ../backend`. Состояние реализации и задачи — [Project TutorFlow](https://github.com/orgs/tutor-flow-org/projects/1).

История до разделения сохранена из [tutorflow](https://github.com/tutor-flow-org/tutorflow) (исходная ревизия d7e83edd2c952279cd92ddfde831b259056f501b). ID и формулировки BR сохранены.

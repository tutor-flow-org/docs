# Перенос прежнего репозитория TutorFlow

Исходный репозиторий: https://github.com/tutor-flow-org/tutorflow. Исходная ревизия dev: `d7e83edd2c952279cd92ddfde831b259056f501b`.

176 Issues перенесены нативно, с сохранением состояний, типов, карточек Project и восстановлением 117 родительских связей и 74 зависимостей. [Карта номеров](issue-map.json). Номера Issues изменились; исходные ссылки могут перенаправлять на новые.

GitHub не поддерживает перенос Pull Requests между репозиториями. В этом каталоге сохранены исходные записи всех 36 PR: описания, статусы, SHA, коммиты, обсуждения и ревью. Слитые изменения уже входят в перенесённую Git-историю соответствующих репозиториев. Закрытые без слияния не превращаются в новые активные задачи.

Точный Git-архив всех 36 исходных head сохранён локально в `.migration/tutorflow-legacy.bundle`; проверен git bundle verify. Старый репозиторий рекомендуется архивировать, не удалять, чтобы сохранить оригинальные URL, ревью и связи.

## Pull Requests

| Исходный PR | Состояние | Репозитории | Продолжение |
|---|---|---|---|
| [#1](pr-history/pr-1.json) | merged | .github, agents, backend, docs, frontend, ops | Включён в перенесённую историю.  |
| [#2](pr-history/pr-2.json) | merged | backend, docs, frontend | Включён в перенесённую историю.  |
| [#3](pr-history/pr-3.json) | merged | agents, docs, frontend, ops | Включён в перенесённую историю.  |
| [#10](pr-history/pr-10.json) | merged | backend, docs, frontend, ops | Включён в перенесённую историю.  |
| [#11](pr-history/pr-11.json) | merged | .github, agents, backend, docs, frontend, ops | Включён в перенесённую историю.  |
| [#13](pr-history/pr-13.json) | merged | .github, agents, ops | Включён в перенесённую историю.  |
| [#14](pr-history/pr-14.json) | closed | frontend | Историческая запись; не слит.  |
| [#15](pr-history/pr-15.json) | closed | backend | Историческая запись; не слит.  |
| [#17](pr-history/pr-17.json) | merged | agents | Включён в перенесённую историю.  |
| [#19](pr-history/pr-19.json) | merged | .github | Включён в перенесённую историю.  |
| [#21](pr-history/pr-21.json) | merged | .github, agents | Включён в перенесённую историю.  |
| [#24](pr-history/pr-24.json) | merged | .github, agents | Включён в перенесённую историю.  |
| [#39](pr-history/pr-39.json) | merged | agents, backend, docs, ops | Включён в перенесённую историю.  |
| [#53](pr-history/pr-53.json) | merged | backend, docs, frontend, ops | Включён в перенесённую историю.  |
| [#69](pr-history/pr-69.json) | merged | agents, backend, docs, ops | Включён в перенесённую историю.  |
| [#86](pr-history/pr-86.json) | merged | backend, docs, ops | Включён в перенесённую историю.  |
| [#94](pr-history/pr-94.json) | merged | backend, docs, ops | Включён в перенесённую историю.  |
| [#104](pr-history/pr-104.json) | merged | backend, docs, ops | Включён в перенесённую историю.  |
| [#111](pr-history/pr-111.json) | merged | backend, ops | Включён в перенесённую историю.  |
| [#121](pr-history/pr-121.json) | merged | backend, docs, ops | Включён в перенесённую историю.  |
| [#123](pr-history/pr-123.json) | merged | backend, ops | Включён в перенесённую историю.  |
| [#128](pr-history/pr-128.json) | merged | backend, docs, ops | Включён в перенесённую историю.  |
| [#189](pr-history/pr-189.json) | merged | agents, backend, docs, ops | Включён в перенесённую историю.  |
| [#199](pr-history/pr-199.json) | closed | backend, ops | Историческая запись; не слит.  |
| [#200](pr-history/pr-200.json) | merged | backend, ops | Включён в перенесённую историю.  |
| [#201](pr-history/pr-201.json) | merged | backend, ops | Включён в перенесённую историю.  |
| [#202](pr-history/pr-202.json) | merged | frontend, ops | Включён в перенесённую историю.  |
| [#203](pr-history/pr-203.json) | closed | backend | Историческая запись; не слит.  |
| [#204](pr-history/pr-204.json) | closed | frontend | Историческая запись; не слит.  |
| [#205](pr-history/pr-205.json) | open | frontend | Дублирует уже слитый PR №207; дерево frontend на head совпадает с исходным dev. https://github.com/tutor-flow-org/frontend/commit/4f57bba |
| [#207](pr-history/pr-207.json) | merged | frontend | Включён в перенесённую историю.  |
| [#208](pr-history/pr-208.json) | open | frontend, ops | Продолжение работы в двух черновиках; исходные коммиты и сценарии сохранены. https://github.com/tutor-flow-org/frontend/pull/3 · https://github.com/tutor-flow-org/ops/pull/4 |
| [#209](pr-history/pr-209.json) | open | backend | Замещён актуальным PR Dependabot: три версии совпадают, FastAPI обновлён дальше (0.165.2 вместо 0.165.1). https://github.com/tutor-flow-org/backend/pull/2 |
| [#210](pr-history/pr-210.json) | open | frontend | Замещён актуальным PR Dependabot: 104 из 106 изменений lockfile совпадают; flatted и lucide-react обновлены дальше. https://github.com/tutor-flow-org/frontend/pull/2 |
| [#211](pr-history/pr-211.json) | open | .github | Оба исходных SHA actions перенесены в актуальные PR Dependabot новых репозиториев. https://github.com/tutor-flow-org/.github/pull/1 · https://github.com/tutor-flow-org/agents/pull/1 · https://github.com/tutor-flow-org/docs/pull/1 · https://github.com/tutor-flow-org/backend/pull/1 · https://github.com/tutor-flow-org/frontend/pull/1 · https://github.com/tutor-flow-org/ops/pull/1 |
| [#212](pr-history/pr-212.json) | open | frontend | Замещён обновлением frontend: вложенный путь typescript-eslint изменён; используемый minimatch 11.0.10 присутствует в новом lockfile. Отдельный дублирующий PR не создан. https://github.com/tutor-flow-org/frontend/pull/2 |

# Matt Pocock Skills

Набор agent skills (slash-команды и поведения), которые загружает Claude Code. Skills разложены по корзинам и используют конфигурацию репозитория, которую создаёт `/setup-matt-pocock-skills`.

## Язык

**Issue tracker**:
Инструмент, в котором живут issues репозитория: GitHub Issues, Linear, локальная markdown-договорённость `.scratch/` или аналог. Skills вроде `to-tickets`, `to-spec` и `triage` читают из него и пишут в него.
_Избегать_: backlog manager, backlog backend, issue host

**Issue**:
Одна отслеживаемая единица работы внутри **Issue tracker**: баг, задача, spec или срез, который создаёт `to-tickets`.
_Избегать_: ticket (использовать только когда цитируются внешние системы, которые называют их tickets, или для **Decision ticket**, см. ниже)

**Decision ticket**:
Единица `wayfinder`: дочерний **Issue** у `wayfinder:map`, который держит *вопрос*, чьё разрешение является решением, а не срезом сборки для исполнения. Уточнение **decision** отличает его от implementation ticket; `wayfinder` вводит термин, затем использует слово "ticket".

**Triage role**:
Каноническая метка конечного автомата, которую ставят на **Issue** во время triage (например `needs-triage`, `ready-for-afk`). Каждая роль сопоставляется с реальной строкой метки в **Issue tracker** через `docs/agents/triage-labels.md`.

## Связи

- **Issue tracker** содержит много **Issues**
- У **Issue** одновременно одна **Triage role**
- **Decision ticket** является **Issue** (дочерним для `wayfinder:map`)

## Зафиксированные неоднозначности

- Слово "backlog" раньше означало и *инструмент*, где лежат issues, и *объём работы* внутри него. Решение: инструмент называется **Issue tracker**; "backlog" больше не используется как термин предметной области.
- "backlog backend" / "backlog manager". Решение: свёрнуто в **Issue tracker**.

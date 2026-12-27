# Scope

Этот репозиторий содержит набор skills, которыми Matt Pocock пользуется каждый день. Он курируется: идеи приветствуются, и каждую судят по планке ниже. Issues нужны, чтобы отслеживать изменения skills. Вопросы и обсуждения идут в [GitHub Discussions](https://github.com/mattpocock/skills/discussions).

## Планка

Идея или issue с обратной связью остаётся открытой, только если проходит **обе** части:

1. **Наблюдаемый сбой.** Описано, что пошло не так в реальной сессии: что запускали, что сделал skill, чего ожидали. Гипотетическое улучшение («было бы лучше, если...») эту часть не проходит.
2. **Соответствует философии.** Не совпадает ни с чем в [`.out-of-scope/`](./.out-of-scope/) или с прошлым отказом, и это не опция конфигурации, не ветка под конкретный harness и не подстройка под чей-то один workflow. Таким место в вашем `CLAUDE.md` / `AGENTS.md` или в форке (skills.sh даёт редактируемую копию).

Размер не важен: правка из одного слова и переписывание проходят одну и ту же планку. Реакции и комментарии +1 в зачёт не идут.

## По корзинам

- **`engineering/`, `productivity/`, `in-progress/`**: планка выше.
- **`misc/`**: заморожено и не сопровождается. Каждый issue закрывается. См. [`frozen-misc-skills.md`](./.out-of-scope/frozen-misc-skills.md).
- **Новые skills**: предложения и вклады закрыты. Если поведение собирается из существующих skills, новый не нужен. См. [`new-skills.md`](./.out-of-scope/new-skills.md).

## Уже решено

Каждый файл в [`.out-of-scope/`](./.out-of-scope/) записывает одну отвергнутую идею и почему. Прочитайте их перед созданием issue:

- [`frozen-misc-skills.md`](./.out-of-scope/frozen-misc-skills.md)
- [`harness-name-collisions.md`](./.out-of-scope/harness-name-collisions.md)
- [`mainstream-issue-trackers-only.md`](./.out-of-scope/mainstream-issue-trackers-only.md)
- [`native-question-tool.md`](./.out-of-scope/native-question-tool.md)
- [`new-skills.md`](./.out-of-scope/new-skills.md)
- [`question-limits.md`](./.out-of-scope/question-limits.md)
- [`setup-skill-verify-mode.md`](./.out-of-scope/setup-skill-verify-mode.md)
- [`subagent-recursion.md`](./.out-of-scope/subagent-recursion.md)

## Неясные issues

Issue, который нельзя оценить по планке, получает один раунд вопросов и метку `needs-info`. Если автор issue не ответил за 14 дней, его закрывают. Отказы закрываются как "not planned".

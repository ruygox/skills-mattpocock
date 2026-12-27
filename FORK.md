# Работа с форком

Этот репозиторий является форком [mattpocock/skills](https://github.com/mattpocock/skills). Повседневная работа идёт в [ruygox/skills-mattpocock](https://github.com/ruygox/skills-mattpocock). Связь с исходным репозиторием сохраняется, чтобы позже можно было забрать изменения автора.

## Remotes

| Remote | URL | Доступ |
| --- | --- | --- |
| `origin` | `https://github.com/ruygox/skills-mattpocock.git` | fetch и push |
| `upstream` | `https://github.com/mattpocock/skills.git` | только fetch (`push` URL равен `no_push`) |

Push, pull request, issues и команды `gh` направлены в `origin`. Не открывайте pull request в `mattpocock/skills`, пока об этом явно не попросили.

Разовая настройка нового клона:

```shell
git remote add upstream https://github.com/mattpocock/skills.git
git remote set-url --push upstream no_push
git config --local remote.pushDefault origin
gh repo set-default ruygox/skills-mattpocock
```

Если `upstream` уже есть, пропустите `git remote add` и задайте только push URL.

Проверка настройки:

```shell
git remote -v
gh repo set-default --view
```

Ожидаемые remotes:

```text
origin    https://github.com/ruygox/skills-mattpocock.git (fetch)
origin    https://github.com/ruygox/skills-mattpocock.git (push)
upstream  https://github.com/mattpocock/skills.git (fetch)
upstream  no_push (push)
```

`gh repo set-default --view` должен напечатать `ruygox/skills-mattpocock`.

## Как обновить форк из upstream

Синхронизация копирует новые коммиты из `mattpocock/skills` в этот форк. Коммиты форка автору не отправляются.

Работайте на чистом дереве или сначала спрячьте локальные изменения.

### Командная строка

```shell
git fetch origin
git fetch upstream
git checkout main
git merge upstream/main
git push origin main
```

Если у `main` нет своих коммитов, Git сделает fast-forward. Если обе стороны изменили одни и те же файлы, разрешите конфликты, затем закоммитьте merge и запушьте в `origin`.

Перед merge можно посмотреть, насколько форк разошёлся с upstream:

```shell
git fetch upstream
git rev-list --left-right --count origin/main...upstream/main
git log --oneline origin/main..upstream/main
```

Два числа означают: коммиты на `origin/main`, которых нет в upstream, затем коммиты на `upstream/main`, которых нет в форке.

### GitHub CLI

Так форк на GitHub обновляется от родителя. Затем локально заберите результат.

```shell
gh repo sync ruygox/skills-mattpocock -b main
git pull origin main
```

Не передавайте `--force`, если не собираетесь перезаписать `main` в форке.

### Сайт GitHub

1. Откройте [ruygox/skills-mattpocock](https://github.com/ruygox/skills-mattpocock).
2. Нажмите **Sync fork**.
3. Нажмите **Update branch**.
4. Локально выполните `git pull origin main`.

Если GitHub сообщит о конфликтах, он предложит pull request для их разрешения. Разрешайте эти конфликты в этом форке. Не перенацеливайте такой pull request на `mattpocock/skills`.

## Как решать конфликты с автором

Документы в этом форке переведены на русский, поэтому конфликт с upstream часто выглядит как расхождение текста, а не как поломка. Сравнивайте смысл, а не совпадение формулировок.

1. Поймите, что изменил автор: поведение skill, правило, ссылку, команду, предупреждение.
2. Перенесите этот смысл в русский текст форка.
3. Команды, пути, URL, имена skills и метки оставляйте как у автора, если сам автор их не менял.
4. Русский перевод сохраняйте. Английский абзац автора не должен затирать уже переведённый документ только потому, что строки не совпали.
5. Если автор удалил или переименовал skill, обновите и русский документ, и ссылки на него.

Конфликт считается решённым, когда форк содержит и смысл обновления автора, и русский текст этого репозитория.

## Релизы

Релизы этого форка живут только в `ruygox/skills-mattpocock`. Старые релизы автора сюда не копируются.

Процесс тот же, что у автора. После push в `main` workflow **Release** открывает или обновляет pull request `chore: version skills`. Этот pull request поднимает версию, дописывает `CHANGELOG.md` и синхронизирует версию в `plugin.json` и `marketplace.json`. Когда pull request влит в `main`, тот же workflow ставит тег и создаёт GitHub Release.

Для этого в настройках репозитория включены Actions, право workflow писать в репозиторий и право GitHub Actions создавать pull request. Заметки релиза ссылаются на `ruygox/skills-mattpocock`.

## После обновления

Установленные копии skills сами не обновляются из этого форка. Повторите установку или линковку, которой пользуетесь для этой копии, если обновлённые файлы должны попасть к локальному агенту.

## Что остаётся на месте

- GitHub по-прежнему помечает репозиторий как форк `mattpocock/skills`.
- Меню **Contribute** и **Sync fork** остаются, потому что связь с форком нужна для будущих обновлений.
- Не нажимайте **Contribute** и **Open pull request**, если базовый репозиторий `mattpocock/skills`.

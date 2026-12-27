<p>
  <a href="https://www.aihero.dev/s/skills-newsletter">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://res.cloudinary.com/total-typescript/image/upload/v1777382277/skills-repo-dark_2x.png">
      <source media="(prefers-color-scheme: light)" srcset="https://res.cloudinary.com/total-typescript/image/upload/v1777382277/skill-repo-light_2x.png">
      <img alt="Skills" src="https://res.cloudinary.com/total-typescript/image/upload/v1777382277/skill-repo-light_2x.png" width="369">
    </picture>
  </a>
</p>

# Skills For Real Engineers

[![skills.sh](https://skills.sh/b/mattpocock/skills)](https://skills.sh/mattpocock/skills)

Мои agent skills, которыми я пользуюсь каждый день для настоящей инженерии, а не vibe coding.

Разрабатывать реальные приложения трудно. Подходы вроде GSD, BMAD и Spec-Kit пытаются помочь, забирая процесс себе. Но при этом они отнимают контроль, и ошибки в процессе становится трудно разбирать.

Эти skills сделаны маленькими, их легко адаптировать и сочетать. Они работают с любой моделью. Они опираются на десятилетия инженерного опыта. Экспериментируйте с ними. Сделайте их своими. Пользуйтесь.

Если хотите следить за изменениями этих skills и за новыми, которые я создаю, можно присоединиться к ~60 000 других разработчиков в моей рассылке:

[Подписаться на рассылку](https://www.aihero.dev/s/skills-newsletter)

## Установка (настройка за 30 секунд)

Плагин обновляет себя сам. [skills.sh](https://skills.sh/mattpocock/skills) копирует редактируемые файлы в ваш проект, и обновлять их нужно вручную. Выберите один способ на агента, потому что установка обоих даст каждый skill дважды.

### 1. Получить skills

<details>
<summary><strong>Claude Code</strong></summary>

```bash
claude plugin install mattpocock-skills@claude-plugins-official
```

По умолчанию обновляется сам.

</details>

<details>
<summary><strong>Codex</strong></summary>

```bash
codex plugin marketplace add mattpocock/skills
codex plugin add mattpocock-skills@mattpocock
```

Обновляется при запуске.

</details>

<details>
<summary><strong>GitHub Copilot</strong> (CLI и VS Code)</summary>

```bash
copilot plugin marketplace add mattpocock/skills
copilot plugin install mattpocock-skills@mattpocock
```

Затем один раз добавьте в `~/.copilot/settings.json`:

```json
{
  "extraKnownMarketplaces": {
    "mattpocock": { "source": { "source": "github", "repo": "mattpocock/skills" }, "autoUpdate": true }
  }
}
```

В VS Code выполните **Chat: Install Plugin From Source** и введите `https://github.com/mattpocock/skills`. Обновляется ежедневно.

</details>

<details>
<summary><strong>Gemini CLI</strong> (ручные обновления)</summary>

```bash
gemini skills install https://github.com/mattpocock/skills.git --path skills/engineering
gemini skills install https://github.com/mattpocock/skills.git --path skills/productivity
```

Чтобы обновить, снова выполните обе команды.

</details>

<details>
<summary><strong>Любой другой агент или редактируемые файлы</strong> (ручные обновления)</summary>

```bash
npx skills@latest add mattpocock/skills -a <agent>  # cursor, opencode, devin, windsurf, amp, pi; omit -a to choose
```

Когда установщик спросит, какие skills взять, включите `setup-matt-pocock-skills`. Для обновления выполните `npx skills@latest update`, а `add` запустите снова, чтобы подхватить новые skills.

Чтобы поставить один skill ровно в том виде, в каком он был на коммите, зафиксируйте установщик и используйте полный SHA:

```bash
npx skills@1.10.1 add https://github.com/mattpocock/skills/tree/<full-sha>/skills/engineering/domain-modeling --copy
```

`skills-lock.json` записывает коммит, с которого skill взят.

</details>

### 2. Запустить `/setup-matt-pocock-skills`

В агенте выполните его один раз на репозиторий. Он:

- Спросит, какой трекер issues вы хотите использовать (GitHub, GitLab, локальные файлы или что-то ещё, что вы опишете)
- Спросит, какие метки вы ставите на tickets при triage (`/triage` использует метки)
- Спросит, куда сохранять документы, которые мы создаём

### 3. Готово, можно начинать.

## Зачем существуют эти skills

Я собрал эти skills, чтобы чинить типичные сбои, которые вижу у Claude Code, Codex и других coding agents.

### #1: Агент сделал не то, что я хотел

> "No-one knows exactly what they want"
>
> David Thomas & Andrew Hunt, [The Pragmatic Programmer](https://www.amazon.co.uk/Pragmatic-Programmer-Anniversary-Journey-Mastery/dp/B0833F1T3V)

**Проблема**. Самый частый сбой в разработке ПО: рассинхрон. Вы думаете, что разработчик понимает, чего вы хотите. Потом видите, что он собрал, и понимаете, что он вас совсем не понял.

В эпоху ИИ то же самое. Между вами и агентом есть разрыв в общении. Лекарство: **сессия grilling**, когда агент задаёт вам подробные вопросы о том, что вы строите.

**Решение**: использовать:

- [`/grill-me`](./skills/productivity/grill-me/SKILL.md): для задач не про код
- [`/grill-with-docs`](./skills/engineering/grill-with-docs/SKILL.md): то же, что [`/grill-me`](./skills/productivity/grill-me/SKILL.md), но с дополнительными возможностями (см. ниже)

Это мои самые популярные skills. Они помогают согласовать задачу с агентом до старта и глубоко продумать изменение. Используйте их _каждый_ раз, когда хотите что-то изменить.

### #2: Агент слишком многословен

> With a ubiquitous language, conversations among developers and expressions of the code are all derived from the same domain model.
>
> Eric Evans, [Domain-Driven-Design](https://www.amazon.co.uk/Domain-Driven-Design-Tackling-Complexity-Software/dp/0321125215)

**Проблема**: в начале проекта разработчики и люди, для которых пишется ПО (эксперты предметной области), обычно говорят на разных языках.

То же напряжение я чувствовал со своими агентами. Агента обычно бросают в проект и просят разбираться в жаргоне по ходу. Поэтому он тратит 20 слов там, где хватило бы одного.

**Решение**: общий язык. Это документ, который помогает агенту расшифровать жаргон проекта.

<details>
<summary>
Пример
</summary>

Вот пример [глоссария](https://github.com/mattpocock/course-video-manager/blob/076a5a7a182db0fe1e62971dd7a68bcadf010f1c/CONTEXT.md) (на том закреплённом коммите файл ещё назывался `CONTEXT.md`, до того как skills переименовали договорённость) из моего репозитория `course-video-manager`. Какой вариант легче читать?

- **ДО**: "There's a problem when a lesson inside a section of a course is made 'real' (i.e. given a spot in the file system)"
- **ПОСЛЕ**: "There's a problem with the materialization cascade"

Эта краткость окупается от сессии к сессии.

</details>

Это встроено в [`/grill-with-docs`](./skills/engineering/grill-with-docs/SKILL.md). Это сессия grilling, но она помогает выстроить общий язык с ИИ и записать трудные для объяснения решения в ADR.

Трудно объяснить, насколько это сильно. Возможно, это самый интересный приём во всём репозитории. Попробуйте и увидите.

> [!TIP]
> У общего языка есть и другие плюсы, кроме меньшей многословности:
>
> - **Переменные, функции и файлы называются единообразно**, на общем языке
> - В результате **по кодовой базе агенту проще ориентироваться**
> - Агент также **тратит меньше токенов на размышление**, потому что у него есть более сжатый язык

### #3: Код не работает

> "Always take small, deliberate steps. The rate of feedback is your speed limit. Never take on a task that’s too big."
>
> David Thomas & Andrew Hunt, [The Pragmatic Programmer](https://www.amazon.co.uk/Pragmatic-Programmer-Anniversary-Journey-Mastery/dp/B0833F1T3V)

**Проблема**: допустим, вы и агент согласовали, что строить. Что делать, если агент _всё равно_ выдаёт ерунду?

Пора смотреть на циклы обратной связи. Без обратной связи о том, как на самом деле работает созданный код, агент летит вслепую.

**Решение**: нужен обычный набор циклов обратной связи: статические типы, доступ к браузеру и автоматические тесты.

Для автоматических тестов критичен цикл red-green-refactor. Агент сначала пишет падающий тест, затем чинит его. Так агент получает стабильный уровень обратной связи и в итоге пишет гораздо лучший код.

Я собрал **skill [`/tdd`](./skills/engineering/tdd/SKILL.md)**, который можно вставить в любой проект. Он поощряет red-green-refactor и даёт агенту много указаний о том, какие тесты хорошие, а какие плохие.

Для отладки я также собрал **skill [`/diagnosing-bugs`](./skills/engineering/diagnosing-bugs/SKILL.md)**, который оборачивает лучшие практики отладки в дисциплинированный цикл с проверкой на каждой фазе.

### #4: Мы собрали ком грязи

> "Invest in the design of the system _every day_."
>
> Kent Beck, [Extreme Programming Explained](https://www.amazon.co.uk/Extreme-Programming-Explained-Embrace-Change/dp/0321278658)

> "The best modules are deep. They allow a lot of functionality to be accessed through a simple interface."
>
> John Ousterhout, [A Philosophy Of Software Design](https://www.amazon.co.uk/Philosophy-Software-Design-2nd/dp/173210221X)

**Проблема**: большинство приложений, собранных с агентами, сложные и их трудно менять. Поскольку агенты резко ускоряют написание кода, они же ускоряют энтропию ПО. Кодовые базы усложняются с невиданной скоростью.

**Решение**: радикально новый подход к разработке с ИИ: заботиться о дизайне кода.

Это встроено в каждый слой этих skills:

- [`/to-spec`](./skills/engineering/to-spec/SKILL.md) расспрашивает вас, какие модули вы затрагиваете, прежде чем создать spec

И что особенно важно, [`/improve-codebase-architecture`](./skills/engineering/improve-codebase-architecture/SKILL.md) обследует кодовую базу на возможности углубить модули и отдаёт вам кандидатов. Рекомендую запускать его на своей кодовой базе раз в несколько дней. Это обследование, а не спасение: на по-настоящему старой кодовой базе он найдёт реальных кандидатов, но сам грязь не распутает.

### Итог

Основы инженерии ПО важны как никогда. Эти skills: моя лучшая попытка сжать эти основы в повторяемые практики, чтобы помочь вам выпускать лучшие приложения в карьере. Пользуйтесь.

## Справочник

Skills делятся по одному признаку: кто может их вызвать. Skills, **вызываемые пользователем**, доступны только когда вы их набираете (например `/grill-me`); их задача оркестрировать. Skills, **вызываемые моделью**, можете вызвать вы _или_ агент сам возьмёт их, когда задача подходит; в них лежит повторяемая дисциплина. Skill, вызываемый пользователем, может вызывать skills, вызываемые моделью, но никогда другой skill, вызываемый пользователем.

### Engineering

Skills, которыми я пользуюсь каждый день для работы с кодом.

**Вызывается пользователем**

- **[ask-matt](./skills/engineering/ask-matt/SKILL.md)**: Спросить, какой skill или поток подходит к вашей ситуации. Маршрутизатор по skills этого репозитория, которые вызываются пользователем.
- **[grill-with-docs](./skills/engineering/grill-with-docs/SKILL.md)**: Сессия grilling, которая заодно строит модель предметной области проекта, уточняет термины и по ходу обновляет `GLOSSARY.md` и ADR.
- **[triage](./skills/engineering/triage/SKILL.md)**: Проводить issues через конечный автомат ролей triage.
- **[improve-codebase-architecture](./skills/engineering/improve-codebase-architecture/SKILL.md)**: Просканировать кодовую базу на возможности углубить модули, показать их визуальным HTML-отчётом, затем пройти grilling по выбранному варианту.
- **[setup-matt-pocock-skills](./skills/engineering/setup-matt-pocock-skills/SKILL.md)**: Настроить этот репозиторий для engineering skills (трекер issues, метки triage, раскладка документов предметной области). Запустите один раз на репозиторий до остальных engineering skills.
- **[to-spec](./skills/engineering/to-spec/SKILL.md)**: Превратить текущий разговор в spec и опубликовать его в трекер issues. Без интервью: только синтез того, что вы уже обсудили.
- **[to-tickets](./skills/engineering/to-tickets/SKILL.md)**: Разбить любой план, spec или разговор на набор tracer-bullet tickets, каждый из которых объявляет свои блокирующие связи. Пишутся текстом в локальный файл или нативными blocking-ссылками в настоящем трекере.
- **[implement](./skills/engineering/implement/SKILL.md)**: Собрать работу, описанную spec или набором tickets, вести `/tdd` на заранее согласованных швах и закрыть работу через `/code-review` перед коммитом.
- **[implement-spec](./skills/engineering/implement-spec/SKILL.md)**: Реализовать целый spec на одной integration-ветке. Ведёт tickets как граф задач, запуская implementer subagents по готовому фронту для максимальной параллельности, затем закрывает работу через `/code-review`.
- **[wayfinder](./skills/engineering/wayfinder/SKILL.md)**: Спланировать огромный кусок работы, который не вмещается в одну сессию агента, как общую карту decision tickets в трекере issues, и разбирать их по одному, пока путь к цели не станет ясным.
- **[retro](./skills/engineering/retro/SKILL.md)**: Предложить улучшения среды coding agent (навигация, автоматические проверки, стандарты кода, steering-файлы, инструменты) после сессии, начиная с самых серьёзных.

**Вызывается моделью**

- **[prototype](./skills/engineering/prototype/SKILL.md)**: Собрать одноразовый прототип, чтобы ответить на вопрос дизайна: либо один HTML-файл, которым можно поделиться, для вопросов о состоянии и логике, либо несколько радикально разных вариантов UI, переключаемых с одного маршрута.
- **[diagnosing-bugs](./skills/engineering/diagnosing-bugs/SKILL.md)**: Дисциплинированный цикл диагностики трудных багов и регрессий производительности: собрать цикл обратной связи, который краснеет на этом баге, затем минимизировать, выдвинуть гипотезу, инструментировать, исправить, проверить регрессию.
- **[research](./skills/engineering/research/SKILL.md)**: Исследовать вопрос по первичным источникам с высоким доверием и записать выводы в Markdown-файл с цитатами в репозитории, запуская это как фонового агента.
- **[tdd](./skills/engineering/tdd/SKILL.md)**: Test-driven development с циклом red-green-refactor. Собирает функции или чинит баги по одному вертикальному срезу.
- **[domain-modeling](./skills/engineering/domain-modeling/SKILL.md)**: Активно строить и уточнять модель предметной области проекта: оспаривать термины по глоссарию, проверять крайними сценариями и по ходу обновлять `GLOSSARY.md` и ADR.
- **[codebase-design](./skills/engineering/codebase-design/SKILL.md)**: Общая дисциплина и словарь для проектирования глубоких модулей: много поведения за маленьким интерфейсом, на чистом шве, с проверкой через этот интерфейс.
- **[code-review](./skills/engineering/code-review/SKILL.md)**: Ревью diff с фиксированной точки по двум осям: **Standards** (следует ли стандартам кода репозитория плюс базовый набор запахов Fowler) и **Spec** (честно ли реализует исходный issue/spec?). Запускается параллельными sub-agents, чтобы одно не загрязняло другое.
- **[pr](./skills/engineering/pr/SKILL.md)**: Какую форму должно иметь тело pull request: краткое резюме как самая маленькая визуализация, которая делает изменение ясным, доказательства до/после что оно работает, и оценка опасности merge (односторонняя или двусторонняя дверь плюс радиус поражения).
- **[wizard](./skills/engineering/wizard/SKILL.md)**: Сгенерировать интерактивный bash-мастер, который проводит человека через шаги, которые может выполнить только он: поднять инфраструктуру, настроить учётные данные или секреты CI, пройти незнакомую стороннюю панель или выполнить разовую миграцию или переключение.

### Productivity

Общие инструменты процесса, не привязанные к коду.

**Вызывается пользователем**

- **[grill-me](./skills/productivity/grill-me/SKILL.md)**: Жёстко допрашивать вас о плане или дизайне, пока не будет закрыта каждая ветка дерева решений.
- **[handoff](./skills/productivity/handoff/SKILL.md)**: Сжать текущий разговор в документ передачи, чтобы другой агент мог продолжить работу.
- **[teach](./skills/productivity/teach/SKILL.md)**: Научить пользователя новому skill или понятию за несколько сессий, используя текущий каталог как stateful учебное пространство.
- **[to-questionnaire](./skills/productivity/to-questionnaire/SKILL.md)**: Превратить решение, которое вы не можете принять в одиночку, в Markdown-анкету для одного человека, который может ответить. Заполняется асинхронно или вместе на встрече. Skill расспрашивает про отправку (кому это, что нужно получить обратно), а не про саму тему.
- **[wait-what](./skills/productivity/wait-what/SKILL.md)**: Запускайте в тот момент, когда сообщение не дошло. Агент заново объясняет сказанное с недостающим контекстом, простым языком, словарем вашего `GLOSSARY.md`.

**Вызывается моделью**

- **[grilling](./skills/productivity/grilling/SKILL.md)**: Жёстко расспрашивать пользователя о плане, решении или идее, пока не будет закрыта каждая ветка дерева решений. Переиспользуемый примитив интервью за `grill-me`, `grill-with-docs`, `triage`, `wayfinder` и `improve-codebase-architecture`.
- **[writing-for-agents](./skills/productivity/writing-for-agents/SKILL.md)**: Как писать документы для агентов: skills, AGENTS.md/CLAUDE.md и любой документ, к которому агент приходит по указателю.

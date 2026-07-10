---
name: browser-handler
description: >
  Open, control, and interact with a real Chrome browser window using your
  personal profile. Navigate sites, fill forms, take screenshots, handle
  captchas by asking you for help, and keep the browser open across turns.
  Use for any "open this URL", "show me that site", "login to service",
  "fill this form", "check this page" task. References web-search and
  human-search for fully automated search — this skill is for when you
  want to SEE the browser and participate.
compatibility: playwright-cli (npx @playwright/cli), Chrome browser
---

# browser-handler

**Интерактивный браузер — ты видишь окно, решаешь каптчи, логинишься.**

Этот скилл для задач, где нужен **реальный браузер с твоим профилем**, а не автоматический поиск:
- «открой сайт, покажи что там»
- «заполни форму / нажми кнопку»
- «проверь что отображается на странице»
- «залогинься в сервис» (ты вводишь пароль в открытом окне)

Для **автоматического поиска и скрапинга** без твоего участия используй:
- `web-search` — многоканальное исследование (параллельные сабагенты, persistence, синтез)
- `human-search` — каскадный скрапинг (5 методов, авточтение)

---

## Core workflow

### 1. Открыть браузер

```bash
playwright-cli -s=browser open --headed --persistent \
  --profile=$HOME/.config/google-chrome/Default
```

- `--persistent` — сохраняет куки, сессии, автологин между сеансами
- headed mode — пользователь видит окно браузера
- `-s=browser` — именованная сессия (живёт, пока не закроешь)
- **НЕ закрывай браузер между шагами**

### 2. Навигация и взаимодействие

```bash
playwright-cli -s=browser goto "https://example.com"
playwright-cli -s=browser snapshot             # посмотреть DOM
playwright-cli -s=browser screenshot           # показать пользователю
playwright-cli -s=browser click e3             # клик по элементу
playwright-cli -s=browser fill e5 "text"       # заполнить поле
playwright-cli -s=browser type "text"          # напечатать
playwright-cli -s=browser press Enter          # нажать клавишу
playwright-cli -s=browser select e9 "option"   # выбрать из списка
```

### 3. Каптча / блокировка

Если сайт просит каптчу, блокирует запрос или требует логина:

```bash
playwright-cli -s=browser screenshot --filename=/tmp/captcha.png
```

Покажи пользователю скриншот и скажи: **«Решите каптчу / войдите в аккаунт в открытом окне браузера, я подожду»**.

Не пытайся решать каптчу автоматически. Не закрывай браузер. Жди, пока пользователь скажет «готово».

### 4. Мульти-табы

```bash
playwright-cli -s=browser tab-new "https://example.com/other"
playwright-cli -s=browser tab-list
playwright-cli -s=browser tab-select 0
playwright-cli -s=browser tab-close 2
```

### 5. Куки и storage

```bash
playwright-cli -s=browser cookie-list
playwright-cli -s=browser cookie-get session_id
playwright-cli -s=browser localstorage-get theme

playwright-cli -s=browser state-save auth.json
playwright-cli -s=browser state-load auth.json
```

### 6. Eval (JavaScript в консоли)

```bash
playwright-cli -s=browser eval "document.title"
playwright-cli -s=browser eval "el => el.textContent" e5
```

### 7. Завершение

Закрывай браузер ТОЛЬКО когда пользователь сказал «хватит», «close», «закрой»:

```bash
playwright-cli -s=browser close
```

---

## Связь с другими скиллами

| Ситуация | Какой скилл | Почему |
|---|---|---|
| «Исследуй тему X» | `web-search` | Параллельные сабагенты, синтез, цитирование |
| «Скрапни URL / найди статью» | `human-search` | Каскад из 5 методов, авточтение |
| «Открой сайт / покажи / заполни форму» | **browser-handler** | Ты видишь окно, решаешь каптчи сам |
| «Сконвертируй / отредактируй файл» | `document-handler` | Routing table для всех форматов |

---

## Важно

- **Не закрывай** браузер между командами — сессия `-s=browser` жива, пока не вызовешь `close`
- **Не игнорируй** каптчи и блокировки — покажи пользователю скриншот и попроси решить
- **Профиль пользователя** не должен быть захардкожен в названиях или путях — используй `$HOME/.config/google-chrome/Default`

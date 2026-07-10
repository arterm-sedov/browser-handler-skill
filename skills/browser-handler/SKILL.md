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

## Выбор режима: что спросить у пользователя

Перед открытием браузера **всегда спрашивай пользователя**:

1. **Какой профиль использовать?**
   - Дефолтный Chrome (`~/.config/google-chrome`) — все закладки, расширения, история
   - Дефолтный профиль `Default` (`~/.config/google-chrome/Default`) — если Chrome уже занят
   - Другой путь (если пользователь скажет сам)

2. **Chrome уже запущен?**
   - Если да → playwright не сможет открыть ещё один экземпляр с тем же профилем
   - Варианты решения (спросить пользователя):
     - **А)** Закрыть Chrome, тогда открою я с полным профилем
     - **Б)** Перезапустить Chrome с remote debugging: `google-chrome --remote-debugging-port=9222`, потом `attach --cdp`
     - **В)** Использовать `--profile=$HOME/.config/google-chrome/Default` (вложенный профиль) — обходит блокировку, но без закладок и расширений

3. **Режим отображения?**
   - `--headed` (видимое окно) — нужно для логина и каптч
   - без `--headed` (headless, невидимый) — только если не нужен твой ввод

---

## Сценарии открытия

### Сценарий А: Chrome закрыт — открыть с полным профилем (рекомендуемый)

Используется, когда пользователь готов закрыть Chrome или Chrome ещё не запущен.

```bash
playwright-cli -s=browser open --headed --persistent \
  --profile=$HOME/.config/google-chrome
```

**Что будет:** откроется обычное окно Chrome со всеми закладками, расширениями, автологином и историей — как будто пользователь сам его открыл.

**Когда использовать:** по умолчанию, если Chrome не занят.

---

### Сценарий Б: Chrome уже запущен — использовать `Default` (без закладок)

Если пользователь не хочет закрывать свой Chrome.

```bash
playwright-cli -s=browser open --headed --persistent \
  --profile=$HOME/.config/google-chrome/Default
```

**Что будет:** откроется отдельное окно Chrome с тем же профилем (куки, сессии), но без расширений и закладок (playwright создаёт свою сессию внутри папки Default, а Chromium блокирует общие файлы). Куки авторизации подтянутся, так что логин не потребуется.

**Когда использовать:** Chrome уже занят, пользователь не хочет его закрывать.

---

### Сценарий В: Attach к запущенному Chrome через CDP

Если Chrome уже запущен с remote debugging, можно управлять им напрямую.

```bash
# Запуск Chrome с remote debugging (делает пользователь):
google-chrome --remote-debugging-port=9222

# Подключение (делаю я):
playwright-cli attach --cdp=http://localhost:9222
```

**Когда использовать:** пользователь готов перезапустить Chrome с флагом `--remote-debugging-port=9222`. Даёт полный доступ к его окну, закладкам и расширениям.

---

## Core workflow

### 1. Открыть браузер

Выбери сценарий A, Б или В (спроси пользователя). По умолчанию:

```bash
playwright-cli -s=browser open --headed --persistent \
  --profile=$HOME/.config/google-chrome
```

- `--headed` — **обязательно** для headed mode (видимое окно). Без него Chrome откроется headless, и пользователь ничего не увидит.
- `--persistent` — сохраняет куки, сессии, автологин между сеансами
- `-s=browser` — именованная сессия (живёт, пока не закроешь)
- **НЕ закрывай браузер между шагами**

### 2. Навигация и взаимодействие

```bash
playwright-cli -s=browser goto "https://example.com"
playwright-cli -s=browser snapshot             # посмотреть DOM
playwright-cli -s=browser screenshot           # показать пользователю на всякий случай
playwright-cli -s=browser click e3             # клик по элементу
playwright-cli -s=browser fill e5 "text"       # заполнить поле
playwright-cli -s=browser type "text"          # напечатать
playwright-cli -s=browser press Enter          # нажать клавишу
playwright-cli -s=browser select e9 "option"   # выбрать из списка
```

### 3. Каптча / блокировка / логин

Если сайт просит каптчу, блокирует запрос или требует логина:

```bash
playwright-cli -s=browser screenshot --filename=/tmp/captcha.png
```

Покажи пользователю скриншот и скажи: **«Решите каптчу / войдите в аккаунт в открытом окне браузера, я подожду»**.

Не пытайся решать каптчу автоматически. Не закрывай браузер. Жди, пока пользователь скажет «готово».

Если окно браузера не появилось на экране — скорее всего забыл флаг `--headed`. Закрой сессию и открой заново с `--headed`.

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

- **Всегда спрашивай** пользователя про режим и профиль перед открытием — не угадывай
- **Не закрывай** браузер между командами — сессия `-s=browser` жива, пока не вызовешь `close`
- **Не игнорируй** каптчи и блокировки — покажи пользователю скриншот и попроси решить
- **`--headed` обязателен** если пользователь должен видеть окно (логин, каптча, просмотр). Без него Chrome стартует в headless-режиме, окна не будет
- **Путь к профилю** — не хардкодь. Используй `$HOME/.config/google-chrome` (родительская папка хрома) или `$HOME/.config/google-chrome/Default` (если Chrome занят). Не указывай `~` — используй `$HOME`
- **Chrome уже запущен** — не паникуй. Предложи пользователю один из сценариев (Б или В)

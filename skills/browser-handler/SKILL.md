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

## ⚠️ Жёсткие правила (нарушать нельзя)

### Правило 1: СНАЧАЛА спроси — потом делай

Перед ЛЮБЫМ открытием браузера **остановись и спроси пользователя** что он хочет:
- «Открыть с полным профилем? (закладки, расширения — но надо закрыть Chrome)»
- «Или с Default-профилем? (работает без закрытия Chrome, но без закладок)»
- «В видимом окне (headed) или невидимом (headless)?»

Не угадывай. Не тыкай наугад. Спроси.

### Правило 2: НЕ закрывай браузер

После того как браузер открыт — **НИ В КОЕМ СЛУЧАЕ НЕ ЗАКРЫВАЙ ЕГО**.

- Не закрывай между командами
- Не закрывай между ответами
- Не закрывай когда пользователь говорит «открой ссылку» — открой в новой вкладке
- Не закрывай если пользователь залогинился — ты сломал ему сессию

Закрывай ТОЛЬКО когда пользователь САМ сказал: «хватит», «close», «закрой», «всё».

### Правило 3: Сессия живёт между твоими ответами

Браузер открывается с `-s=browser` — это именованная сессия. Она сохраняется между ответами агента. Не создавай новую сессию если старая ещё жива. Проверяй:

```bash
playwright-cli -s=browser tab-list
```

Если команда выполняется — сессия жива, используй её.

---

## Выбор режима: что спросить у пользователя

Перед открытием браузера остановись и спроси пользователя:

1. **Какой профиль использовать?**
   - Дефолтный Chrome (`~/.config/google-chrome`) — все закладки, расширения, история. Требует закрыть Chrome если он запущен.
   - Профиль `Default` (`~/.config/google-chrome/Default`) — работает параллельно с уже запущенным Chrome, но без закладок и расширений.

2. **Chrome уже запущен?**
   - Если да → playwright не сможет открыть ещё один экземпляр с тем же профилем. Варианты:
     - **А)** Пользователь закрывает Chrome → открываю с полным профилем
     - **Б)** Просто открываю с `--profile=.../Default` (без закладок, но быстро)
     - **В)** Пользователь перезапускает Chrome с remote debugging и я подключаюсь

3. **Режим отображения?**
   - `--headed` (видимое окно) — нужно для логина, каптч, просмотра сайтов
   - без `--headed` (headless) — только если пользователю не нужно видеть окно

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

**НЕ ЗАКРЫВАЙ браузер самостоятельно.** Никогда. Даже если кажется что сессия не нужна.

Закрывай ТОЛЬКО когда пользователь явно сказал: «хватит», «close», «закрой», «всё», «выключи».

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

- **СНАЧАЛА спроси — потом делай.** Никогда не открывай браузер без согласования с пользователем.
- **НЕ ЗАКРЫВАЙ браузер.** Ни между командами, ни между ответами. Сессия `-s=browser` живёт, пока пользователь не скажет «хватит».
- **Проверяй сессию** перед открытием новой: `playwright-cli -s=browser tab-list`. Если жива — используй.
- **`--headed` обязателен** если пользователь должен видеть окно. Без него Chrome headless — окна не будет.
- **Не игнорируй** каптчи и блокировки — покажи скриншот, попроси решить в окне, жди.
- **Путь к профилю** — не хардкодь. Используй `$HOME/.config/google-chrome` (полный профиль) или `$HOME/.config/google-chrome/Default` (если Chrome занят).
- **Chrome занят** — предложи варианты: закрыть Chrome / открыть Default / remote debugging.

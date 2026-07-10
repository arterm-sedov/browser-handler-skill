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
playwright-cli -s=browser snapshot             # посмотреть структуру DOM
playwright-cli -s=browser screenshot           # показать пользователю что на экране
playwright-cli -s=browser click e3             # клик по элементу (ref из snapshot)
playwright-cli -s=browser dblclick e7          # двойной клик
playwright-cli -s=browser hover e9             # наведение мыши
playwright-cli -s=browser fill e5 "text"       # заполнить поле (заменяет всё)
playwright-cli -s=browser type "text"          # допечатать текст в текущий элемент
playwright-cli -s=browser press Enter          # нажать клавишу
playwright-cli -s=browser select e9 "option"   # выбрать из выпадающего списка
playwright-cli -s=browser check e12            # отметить чекбокс
playwright-cli -s=browser uncheck e12          # снять чекбокс
```

**Работа с формами — пошагово:**

1. `snapshot` — найти ref элемента (поле ввода, кнопка, список)
2. `fill ref "текст"` — ввести данные (очищает поле перед вводом)
3. `type "текст"` — если нужно дописать к уже введённому
4. `press Enter` — отправить форму
5. `click ref` — нажать кнопку отправки если нет Enter

**Mouse API** (для сложных сценариев):

```bash
playwright-cli -s=browser mousemove 150 300    # переместить мышь
playwright-cli -s=browser mousedown            # зажать кнопку
playwright-cli -s=browser mouseup              # отпустить кнопку
playwright-cli -s=browser mousewheel 0 100     # прокрутить
playwright-cli -s=browser drag e2 e8           # перетащить элемент
```

### 3. Поиск в Google / Яндекс

Чтобы что-то найти — открой новую вкладку и делай GET-запрос к поисковику:

```bash
playwright-cli -s=browser tab-new "https://www.google.com/search?q=what+to+search"
# или по-русски
playwright-cli -s=browser tab-new "https://ya.ru/search?text=что+искать"
```

**Извлечение результатов поиска** — используй eval с селекторами:

```bash
# Заголовки результатов (h3 в Google)
playwright-cli -s=browser eval \
  "Array.from(document.querySelectorAll('h3')).map(h => h.innerText).join('\\n')"

# Сниппеты (описания под ссылками)
playwright-cli -s=browser eval \
  "Array.from(document.querySelectorAll('.VwiC3b')).map(d => d.innerText).join('\\n---\\n')"

# Заголовки + ссылки вместе
playwright-cli -s=browser eval \
  "Array.from(document.querySelectorAll('a')).filter(a => a.href && a.innerText).map(a => a.href + ' | ' + a.innerText).join('\\n')"
```

Не пытайся кликать по ссылкам в поисковой выдаче через ref — поисковики динамические. Используй `goto` на нужный URL.

### 4. Извлечение данных со страницы (read page)

Чтобы быстро понять что на странице — читай текст:

```bash
# Весь видимый текст (первые 2000 символов)
playwright-cli -s=browser eval "document.body.innerText.substring(0, 2000)"

# Заголовок страницы
playwright-cli -s=browser eval "document.title"

# Текущий URL
playwright-cli -s=browser eval "window.location.href"

# Конкретный элемент по селектору
playwright-cli -s=browser eval \
  "document.querySelector('h1')?.innerText"

# Список элементов
playwright-cli -s=browser eval \
  "Array.from(document.querySelectorAll('.some-class')).map(el => el.innerText)"

# Все инпуты на странице (названия, типы, placeholder)
playwright-cli -s=browser eval \
  "Array.from(document.querySelectorAll('input, select, textarea')).map(el => (el.placeholder || el.name || el.id) + ' | type=' + (el.type || el.tagName)).join('\\n')"

# Все ссылки с URL
playwright-cli -s=browser eval \
  "Array.from(document.querySelectorAll('a[href]')).map(a => a.href + ' | ' + a.innerText.trim()).filter(x => x).join('\\n')"
```

**Загрузка файла** (когда нужно прикрепить файл к форме):

```bash
playwright-cli -s=browser upload /path/to/file.pdf
```

Ref для upload ищется по `input[type=file]` или по области drag&drop.

### 5. Каптча / блокировка / логин

Если сайт просит каптчу, блокирует запрос или требует логина:

```bash
playwright-cli -s=browser screenshot --filename=/tmp/captcha.png
```

Покажи пользователю скриншот и скажи: **«Решите каптчу / войдите в аккаунт в открытом окне браузера, я подожду»**.

Не пытайся решать каптчу автоматически. Не закрывай браузер. Жди, пока пользователь скажет «готово».

Если окно браузера не появилось на экране — скорее всего забыл флаг `--headed`. Закрой сессию и открой заново с `--headed`.

### 6. Мульти-табы

Много вкладок — открывай новые, переключайся, закрывай:

```bash
# Новая вкладка с URL
playwright-cli -s=browser tab-new "https://example.com"

# Список всех открытых вкладок
playwright-cli -s=browser tab-list

# Переключиться на вкладку 0 (индекс)
playwright-cli -s=browser tab-select 0

# Закрыть вкладку 2
playwright-cli -s=browser tab-close 2
```

Все вкладки живут в одной сессии `-s=browser`. Не закрывай сессию между переключениями.

### 7. Куки и storage

```bash
playwright-cli -s=browser cookie-list
playwright-cli -s=browser cookie-get session_id
playwright-cli -s=browser localstorage-get theme

playwright-cli -s=browser state-save auth.json
playwright-cli -s=browser state-load auth.json
```

### 8. Завершение

**НЕ ЗАКРЫВАЙ браузер самостоятельно.** Никогда. Даже если кажется что сессия не нужна.

Закрывай ТОЛЬКО когда пользователь явно сказал: «хватит», «close», «закрой», «всё», «выключи».

```bash
playwright-cli -s=browser close
```

### 9. Скачивание файлов (download event)

Многие сайты скачивают файл по клику (экспорт документов, генерация PDF, выгрузка отчётов). Playwright ловит это через download event — триггерится через `run-code`:

```bash
playwright-cli -s=browser run-code "async (page) => {
  const [download] = await Promise.all([
    page.waitForEvent('download'),
    page.locator('<selector>').click()
  ]);
  const filename = download.suggestedFilename();
  const savePath = '$HOME/Downloads/' + filename;
  await download.saveAs(savePath);
  return { filename, savePath };
}"
```

Возвращает `{ filename, savePath }` — потом обработай файл соответствующим скиллом:
- `.odt/.docx/.xlsx/.pptx` → `document-handler` → конкретный скилл
- `.pdf` → `pdf`
- Всё остальное → предложи пользователю или используй спец-инструмент

### 10. Когда `click()` не срабатывает (SPA)

**Признаки:** клик прошёл, в `run-code` посмотрел DOM — пусто. Или меню открылось у пользователя, а в DOM ничего нет (это значит другой инстанс React-tree).

**Причины (почему Playwright click промахивается):**

1. **Hover-trigger меню** — открывается по наведению, не по клику
2. **Кастомный pointerdown handler** — React слушает `mousedown`/`pointerdown`, а стандартный `click` игнорирует
3. **Анимация закрытия** — цепочка кликов рвётся из-за CSS-анимации
4. **React Portal** — меню рендерится вне обычного tree, не находится через обычные селекторы

**Стратегии по порядку (пробуй следующую, если предыдущая не сработала):**

**A. Hover вместо click** (если меню hover-trigger):
```bash
playwright-cli -s=browser hover "text=<menu item name>"
```

**B. Playwright `run-code` с удержанием курсора** (имитация человека):
```bash
playwright-cli -s=browser run-code "async (page) => {
  await page.locator('<hover-target>').hover();
  await page.waitForTimeout(150);
  await page.locator('<click-target>').click();
}"
```

**C. Кастомные mouse events** (если SPA ловит mousedown):
```bash
playwright-cli -s=browser run-code "async (page) => {
  await page.locator('<target>').dispatchEvent('mousedown');
  await page.waitForTimeout(100);
  await page.locator('<target>').dispatchEvent('mouseup');
}"
```

**D. Через keyboard navigation** (если меню keyboard-accessible):
```bash
playwright-cli -s=browser run-code "async (page) => {
  await page.locator('<trigger>').focus();
  await page.keyboard.press('ArrowDown');
  await page.keyboard.press('ArrowDown');
  await page.keyboard.press('Enter');
}"
```

**E. Просить пользователя кликнуть самому** — последний резерв для SPA, где Playwright-манипуляции не срабатывают:
> «Кликни сам в открытом окне, потом скажи что произошло — я подхвачу результат через download event / проверку DOM / новое окно».

### 11. Подменю (nested menus)

Когда пункт меню показывает вложенное подменю (напр. «Экспорт → PDF/DOCX/ODT»), это почти всегда **hover-trigger**:

```bash
# Открыть родительское меню
playwright-cli -s=browser click "<trigger>"

# Hover вместо click на пункт с подменю
playwright-cli -s=browser hover "text=<item with submenu>"

# Подождать пока подменю появится
playwright-cli -s=browser eval "document.querySelector('[role=menu][data-level=2], .submenu, [aria-expanded=true]')?.innerText"

# Hover (не click!) на пункт подменю
playwright-cli -s=browser hover "text=<submenu item>"

# Если надо реально кликнуть:
playwright-cli -s=browser click "text=<submenu item>"
```

Полезный диагностический приём — искать роль menu на нескольких уровнях:
```bash
# Сколько уровней menu сейчас открыто
playwright-cli -s=browser eval "document.querySelectorAll('[role=menu]').length"
```

### 12. Cross‑origin iframe (ограничение)

Если контент внутри `<iframe>` с другого домена — Playwright не может:
- читать/изменять DOM внутри фрейма (блокировка same-origin)
- слушать download-события, инициированные внутри фрейма
- `.click()`, `.fill()` и другие команды во фрейм не работают

**Признак:** snapshot показывает `<iframe>`, но внутри пусто.

**Стратегии обхода:**

**A. Если известен конечный URL файла** — открой напрямую:
```bash
playwright-cli -s=browser tab-new "https://example.com/file.pdf"
```

**B. Если URL формируется через API** — мониторь сетевые запросы:
```bash
playwright-cli -s=browser run-code "async (page) => {
  const urls = [];
  page.on('response', r => {
    if (r.url().includes('download')) urls.push(r.url());
  });
  await page.waitForTimeout(5000);
  return urls;
}"
```

**C. Попросить пользователя** скопировать ссылку на файл из iframe — получишь URL вручную.

**D. Если iframe same-origin** (редко) — используй `frameLocator`:
```bash
playwright-cli -s=browser run-code "async (page) => {
  const frame = page.frameLocator('iframe');
  await frame.getByText('Download').click();
}"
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

## Безопасность (НИКАКИХ секретов)

**Категорически нельзя:**

1. **Показывать пользователю** его email, username, пароли, куки, токены — в тексте ответа, в eval, в логах
2. **Хардкодить** пути с именем пользователя. Используй `$HOME/.config/google-chrome` — никогда `/home/username/.config/...`
3. **Выводить** содержимое `cookie-list` или `localstorage-get` в ответ пользователю — только если он сам явно попросит
4. **Сохранять** скриншоты с видимыми credentials. Если на странице пароль/токен — обрежь скриншот или не показывай

**Правило:** всё что может идентифицировать пользователя (email, логин, пути с именем) — не должно появляться в ответах агента.

---

## Важно

- **СНАЧАЛА спроси — потом делай.** Никогда не открывай браузер без согласования с пользователем.
- **НЕ ЗАКРЫВАЙ браузер.** Ни между командами, ни между ответами. Сессия `-s=browser` живёт, пока пользователь не скажет «хватит».
- **Для SPA пробуй hover в первую очередь** — почти все подменю открываются по наведению. Если меню не появляется через `click()`, пробуй `hover`. Крайний случай — попросить пользователя кликнуть самому.
- **Скачиваемые файлы** подхватывай через `download` event в `run-code`. Прямой click на ссылку в SPA часто инициирует download неявно.
- **Проверяй сессию** перед открытием новой: `playwright-cli -s=browser tab-list`. Если жива — используй.
- **`--headed` обязателен** если пользователь должен видеть окно. Без него Chrome headless — окна не будет.
- **Не игнорируй** каптчи и блокировки — покажи скриншот, попроси решить в окне, жди.
- **Путь к профилю** — не хардкодь. Используй `$HOME/.config/google-chrome` (полный профиль) или `$HOME/.config/google-chrome/Default` (если Chrome занят).
- **Chrome занят** — предложи варианты: закрыть Chrome / открыть Default / remote debugging.

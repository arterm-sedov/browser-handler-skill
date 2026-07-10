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

**Interactive browser — user sees the window, solves captchas, logs in.**

This skill is for tasks that need a **real browser with the user's profile**, not automated search:
- "open this URL, show me what's there"
- "fill this form / click that button"
- "check what's displayed on this page"
- "log into a service" (user types password in the open window)

For **fully automated search and scraping** without user participation use:
- `web-search` — multi-channel research (parallel subagents, persistence, synthesis)
- `human-search` — cascaded scraping (5 tiers, auto-repair)

---

## Hard rules (must not break)

### Rule 1: ASK FIRST — then act

Before ANY browser open, **stop and ask the user** what they want:
- "Open with full profile? (bookmarks, extensions — requires closing Chrome)"
- "Or with Default profile? (works without closing Chrome, but no bookmarks)"
- "Visible window (headed) or invisible (headless)?"

Do not guess. Do not try to outsmart. Ask.

### Rule 2: DO NOT close the browser

Once the browser is open, **NEVER, UNDER ANY CIRCUMSTANCES, CLOSE IT**.

- Do not close between commands
- Do not close between replies
- Do not close when the user says "open this URL" — open a new tab instead
- Do not close if the user just logged in — you break their session

Close ONLY when the user explicitly says: "enough", "close", "stop", "done".

### Rule 3: Session lives across agent turns

The browser opens with `-s=browser` — a named session. It persists between agent replies. Do not create a new session if the old one is still alive. Check:

```bash
playwright-cli -s=browser tab-list
```

If the command succeeds, the session is alive — reuse it.

---

## Mode selection: what to ask the user

Before opening the browser, stop and ask the user:

1. **Which profile?**
   - Default Chrome (`~/.config/google-chrome`) — full bookmarks, extensions, history. Requires closing Chrome if it's running.
   - `Default` profile (`~/.config/google-chrome/Default`) — works alongside running Chrome, but no bookmarks or extensions.

2. **Is Chrome already running?**
   - If yes → playwright cannot open another instance with the same profile. Options:
     - **A)** User closes Chrome → open with full profile
     - **B)** Open with `--profile=.../Default` (no bookmarks, but fast)
     - **C)** User restarts Chrome with remote debugging, agent attaches

3. **Display mode?**
   - `--headed` (visible window) — required for login, captchas, site viewing
   - without `--headed` (headless) — only if user doesn't need to see the window

---

## Open scenarios

### Scenario A: Chrome closed — open with full profile (recommended)

Use when the user is willing to close Chrome or Chrome isn't running yet.

```bash
playwright-cli -s=browser open --headed --persistent \
  --profile=$HOME/.config/google-chrome
```

**What happens:** a normal Chrome window opens with all bookmarks, extensions, saved logins, and history — as if the user opened it themselves.

**When to use:** default, if Chrome is not busy.

---

### Scenario B: Chrome is busy — use `Default` (no bookmarks)

Use when the user doesn't want to close their running Chrome.

```bash
playwright-cli -s=browser open --headed --persistent \
  --profile=$HOME/.config/google-chrome/Default
```

**What happens:** a separate Chrome window opens with the same profile cookies/sessions but without extensions and bookmarks (playwright creates its own session inside the Default directory, and Chromium locks shared files). Auth cookies carry over, so re-login is usually not needed.

**When to use:** Chrome is already running, user won't close it.

---

### Scenario C: Attach to running Chrome via CDP

If Chrome is already running with remote debugging, control it directly.

```bash
# User starts Chrome with remote debugging:
google-chrome --remote-debugging-port=9222

# Agent attaches:
playwright-cli attach --cdp=http://localhost:9222
```

**When to use:** user is willing to restart Chrome with `--remote-debugging-port=9222`. Gives full access to their window, bookmarks, and extensions.

---

## Core workflow

### 1. Open browser

Pick scenario A, B, or C (ask the user). Default:

```bash
playwright-cli -s=browser open --headed --persistent \
  --profile=$HOME/.config/google-chrome
```

- `--headed` — **mandatory** for headed mode (visible window). Without it, Chrome opens headless — no window appears.
- `--persistent` — preserves cookies, sessions, saved logins between sessions
- `-s=browser` — named session (lives until closed)
- **DO NOT close the browser between steps**

### 2. Navigation and interaction

```bash
playwright-cli -s=browser goto "https://example.com"
playwright-cli -s=browser snapshot             # inspect DOM structure
playwright-cli -s=browser screenshot           # show the user what's on screen
playwright-cli -s=browser click e3             # click element (ref from snapshot)
playwright-cli -s=browser dblclick e7          # double click
playwright-cli -s=browser hover e9             # mouse hover
playwright-cli -s=browser fill e5 "text"       # fill field (replaces all content)
playwright-cli -s=browser type "text"          # append text to current element
playwright-cli -s=browser press Enter          # press a key
playwright-cli -s=browser select e9 "option"   # select from dropdown
playwright-cli -s=browser check e12            # check a checkbox
playwright-cli -s=browser uncheck e12          # uncheck a checkbox
```

**Form workflow step by step:**

1. `snapshot` — find ref of target element (input, button, list)
2. `fill ref "text"` — enter data (clears field first)
3. `type "text"` — append to already entered text
4. `press Enter` — submit the form
5. `click ref` — click submit button if Enter doesn't work

**Mouse API** (for complex scenarios):

```bash
playwright-cli -s=browser mousemove 150 300    # move mouse to absolute coords
playwright-cli -s=browser mousedown            # press mouse button
playwright-cli -s=browser mouseup              # release mouse button
playwright-cli -s=browser mousewheel 0 100     # scroll
playwright-cli -s=browser drag e2 e8           # drag and drop
```

### 3. Search (Google / Yandex / others)

To find something, open a new tab and do a GET request to the search engine:

```bash
playwright-cli -s=browser tab-new "https://www.google.com/search?q=what+to+search"
playwright-cli -s=browser tab-new "https://ya.ru/search?text=what+to+search"
```

**Extracting search results** — use eval with selectors:

```bash
# Result titles (h3 in Google)
playwright-cli -s=browser eval \
  "Array.from(document.querySelectorAll('h3')).map(h => h.innerText).join('\\n')"

# Result snippets (descriptions under links)
playwright-cli -s=browser eval \
  "Array.from(document.querySelectorAll('.VwiC3b')).map(d => d.innerText).join('\\n---\\n')"

# Titles + URLs together
playwright-cli -s=browser eval \
  "Array.from(document.querySelectorAll('a')).filter(a => a.href && a.innerText).map(a => a.href + ' | ' + a.innerText).join('\\n')"
```

Do not try to click links in search results via ref — search engines are dynamic. Use `goto` on the target URL.

### 4. Extract page data

To quickly understand what's on a page, read the text:

```bash
# All visible text (first 2000 chars)
playwright-cli -s=browser eval "document.body.innerText.substring(0, 2000)"

# Page title
playwright-cli -s=browser eval "document.title"

# Current URL
playwright-cli -s=browser eval "window.location.href"

# Specific element by selector
playwright-cli -s=browser eval \
  "document.querySelector('h1')?.innerText"

# List of elements
playwright-cli -s=browser eval \
  "Array.from(document.querySelectorAll('.some-class')).map(el => el.innerText)"

# All inputs on the page (names, types, placeholders)
playwright-cli -s=browser eval \
  "Array.from(document.querySelectorAll('input, select, textarea')).map(el => (el.placeholder || el.name || el.id) + ' | type=' + (el.type || el.tagName)).join('\\n')"

# All links with URLs
playwright-cli -s=browser eval \
  "Array.from(document.querySelectorAll('a[href]')).map(a => a.href + ' | ' + a.innerText.trim()).filter(x => x).join('\\n')"
```

**File upload** (attach a file to a form):

```bash
playwright-cli -s=browser upload /path/to/file.pdf
```

Ref for upload targets `input[type=file]` or drag-and-drop zones.

### 5. Captcha / block / login

If a site asks for a captcha, blocks requests, or requires login:

```bash
playwright-cli -s=browser screenshot --filename=/tmp/captcha.png
```

Show the screenshot to the user: **"Please solve the captcha / log in the open browser window — I'll wait."**.

Do not attempt to solve captchas automatically. Do not close the browser. Wait until the user says "done".

If the browser window didn't appear on screen, you likely forgot the `--headed` flag. Close the session and reopen with `--headed`.

### 6. Multi-tab

```bash
# New tab with URL
playwright-cli -s=browser tab-new "https://example.com"

# List all open tabs
playwright-cli -s=browser tab-list

# Switch to tab 0 (by index)
playwright-cli -s=browser tab-select 0

# Close tab 2
playwright-cli -s=browser tab-close 2
```

All tabs live in the same `-s=browser` session. Do not close the session between switches.

### 7. Cookies and storage

```bash
playwright-cli -s=browser cookie-list
playwright-cli -s=browser cookie-get session_id
playwright-cli -s=browser localstorage-get theme

playwright-cli -s=browser state-save auth.json
playwright-cli -s=browser state-load auth.json
```

### 8. Shutdown

**DO NOT close the browser yourself.** Ever. Even if you think the session is no longer needed.

Close ONLY when the user explicitly says: "enough", "close", "stop", "done".

```bash
playwright-cli -s=browser close
```

### 9. File download (download event)

Many sites download a file on click (document export, PDF generation, report download). Playwright catches this via the download event — trigger it with `run-code`:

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

Returns `{ filename, savePath }` — then process the file with the appropriate skill:
- `.odt/.docx/.xlsx/.pptx` → `document-handler` → specific skill
- `.pdf` → `pdf`
- Everything else → ask the user or use a specialized tool

### 10. When `click()` fails (SPA)

**Symptoms:** click went through, but `run-code` DOM check shows nothing. Or the user says the menu is open but the agent's DOM queries return empty (different React tree instance).

**Why Playwright click may miss:**

1. **Hover-trigger menu** — opens on hover, not click
2. **Custom pointerdown handler** — React listens for `mousedown`/`pointerdown`, ignores standard `click`
3. **Close animation** — click chain breaks due to CSS animation
4. **React Portal** — menu renders outside the normal DOM tree, not found by regular selectors

**Strategies in order (try next if previous didn't work):**

**A. Hover instead of click** (if menu is hover-trigger):
```bash
playwright-cli -s=browser hover "text=<menu item name>"
```

**B. `run-code` with cursor hold** (mimics a human):
```bash
playwright-cli -s=browser run-code "async (page) => {
  await page.locator('<hover-target>').hover();
  await page.waitForTimeout(150);
  await page.locator('<click-target>').click();
}"
```

**C. Custom mouse events** (if SPA listens for mousedown):
```bash
playwright-cli -s=browser run-code "async (page) => {
  await page.locator('<target>').dispatchEvent('mousedown');
  await page.waitForTimeout(100);
  await page.locator('<target>').dispatchEvent('mouseup');
}"
```

**D. Keyboard navigation** (if menu is keyboard-accessible):
```bash
playwright-cli -s=browser run-code "async (page) => {
  await page.locator('<trigger>').focus();
  await page.keyboard.press('ArrowDown');
  await page.keyboard.press('ArrowDown');
  await page.keyboard.press('Enter');
}"
```

**E. Ask the user to click** — last resort for SPA where Playwright manipulations fail:
> "Please click it yourself in the open browser window, then tell me what happened — I'll catch the result via download event / DOM check / new tab."

### 11. Nested menus (submenus)

When a menu item shows a nested submenu (e.g. "Export → PDF/DOCX/ODT"), it is almost always **hover-trigger**:

```bash
# Open parent menu
playwright-cli -s=browser click "<trigger>"

# Hover (not click!) on the item that has a submenu
playwright-cli -s=browser hover "text=<item with submenu>"

# Wait for submenu to appear
playwright-cli -s=browser eval "document.querySelector('[role=menu][data-level=2], .submenu, [aria-expanded=true]')?.innerText"

# Hover (not click!) on the submenu item
playwright-cli -s=browser hover "text=<submenu item>"

# If you actually need to click:
playwright-cli -s=browser click "text=<submenu item>"
```

Useful diagnostic — count menu levels:
```bash
# How many menu levels are currently open
playwright-cli -s=browser eval "document.querySelectorAll('[role=menu]').length"
```

### 12. Cross-origin iframe (limitation)

If content is inside a cross-origin `<iframe>` — Playwright cannot:
- read/modify DOM inside the frame (same-origin restriction)
- listen for download events initiated inside the frame
- `.click()`, `.fill()` and other commands on frame elements

**Clue:** snapshot shows `<iframe>` but nothing inside.

**Workarounds:**

**A. If you know the final file URL** — open directly:
```bash
playwright-cli -s=browser tab-new "https://example.com/file.pdf"
```

**B. If the URL comes from an API** — monitor network requests:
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

**C. Ask the user** to copy the file URL from the iframe — get the URL manually.

**D. If iframe is same-origin** (rare) — use `frameLocator`:
```bash
playwright-cli -s=browser run-code "async (page) => {
  const frame = page.frameLocator('iframe');
  await frame.getByText('Download').click();
}"
```

---

## Related skills

| Use case | Skill | Reason |
|---|---|---|
| "Research topic X" | `web-search` | Parallel subagents, synthesis, citations |
| "Scrape this URL / find article" | `human-search` | 5-tier cascade, auto-repair |
| "Open a site / show / fill a form" | **browser-handler** | User sees window, solves captchas |
| "Convert / edit a file" | `document-handler` | Routing table for all formats |

---

## Security (NO secrets)

**Strictly forbidden:**

1. **Show** the user's email, username, passwords, cookies, tokens — in replies, eval output, or logs
2. **Hardcode** paths with the user's name. Use `$HOME/.config/google-chrome` — never `/home/username/.config/...`
3. **Output** `cookie-list` or `localstorage-get` contents to the user — unless they explicitly ask
4. **Keep** screenshots with visible credentials. If the page shows a password/token — crop the screenshot or don't show it

**Rule:** anything that could identify the user (email, login, paths with names) must not appear in agent replies.

---

## Summary

- **ASK FIRST — then act.** Never open a browser without user consent.
- **DO NOT close the browser.** Not between commands, not between replies. The `-s=browser` session lives until the user says "enough".
- **Check session** before opening a new one: `playwright-cli -s=browser tab-list`. If alive, reuse.
- **`--headed` is mandatory** if the user should see the window. Without it, Chrome runs headless — no window.
- **For SPA, try hover first** — most submenus open on hover. If `click()` doesn't trigger the menu, try `hover`. Last resort: ask user to click.
- **Downloaded files** — catch via `download` event in `run-code`. A direct click on a link in an SPA often triggers a download implicitly.
- **Don't ignore** captchas and blocks — show a screenshot, ask the user to solve it in the window, wait.
- **Profile path** — not hardcoded. Use `$HOME/.config/google-chrome` (full profile) or `$HOME/.config/google-chrome/Default` (if Chrome is busy).
- **Chrome busy** — offer options: close Chrome / open Default / remote debugging.

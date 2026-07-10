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
---

# browser-handler

Interactive headed Chrome control with your personal profile, human-in-the-loop
for captchas/blocks, and persistent session across turns.

## Core workflow

1. **Open** — Launch Chrome headed with persistent profile
2. **Navigate / interact** — Go to URLs, click, fill, screenshot
3. **Captcha / block** → screenshot → ask user for help
4. **Keep alive** — Browser stays open between turns
5. **Close** — Only on explicit "хватит" / "close" / `playwright-cli -s=browser close`

## Commands (via `playwright-cli -s=browser`)

| Command | Description |
|---------|-------------|
| `open --persistent --profile=$HOME/.config/google-chrome/Default` | Open Chrome headed with your profile |
| `goto <url>` | Navigate to a URL |
| `click <selector>` | Click an element |
| `fill <selector> <text>` | Fill a form field |
| `type <selector> <text>` | Type into an element |
| `press <key>` | Press a keyboard key |
| `select <selector> <value>` | Select an option |
| `snapshot` | Get accessible DOM snapshot |
| `screenshot` | Take a screenshot |
| `eval <script>` | Run JS in page context |
| `tab-new` | Open new tab |
| `tab-select <index>` | Switch to tab |
| `tab-close` | Close current tab |
| `cookie-list` | List all cookies |
| `cookie-get <name>` | Get a cookie |
| `cookie-set <name> <value>` | Set a cookie |
| `close` | Close browser |

## Related skills

- **web-search** — Multi-channel automated research without browser UI
- **human-search** — Cascading scrape/search with anti-bot resilience

For fully automated search/scraping without your participation, use `web-search`
(multi-channel research) or `human-search` (cascading scraping with anti-bot
resilience). This skill is for interactive work when you want to **see** the
browser.

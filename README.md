# browser-handler-skill

Interactive browser control skill for [opencode](https://opencode.ai) — opens a **headed** Chrome window with your **personal profile** so you can see and participate in browser sessions.

## What it does

- Opens Chrome headed with a persistent profile (cookies, autologin, extensions)
- Navigates, clicks, fills forms, takes screenshots
- Pauses for human input when captchas or login blocks appear
- Keeps the browser alive across turns — close only on explicit command
- Delegates automated search/scraping to `web-search` / `human-search` skills

## Requirements

- opencode
- [playwright-cli](https://github.com/anomalyco/playwright-cli) installed and in `$PATH`
- Google Chrome (or Chromium)
- `~/.agents/skills/browser-handler` symlinked to `skills/browser-handler`

## Usage

```
playwright-cli -s=browser open --persistent --profile=$HOME/.config/google-chrome/Default
playwright-cli -s=browser goto https://example.com
playwright-cli -s=browser screenshot
playwright-cli -s=browser close
```

## License

MIT

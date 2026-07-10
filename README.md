# browser-handler Skill

Interactive browser automation for AI coding agents. Opens your real Chrome with your personal profile, headed (visible window), and keeps it open — you see everything, solve captchas, and log in yourself.

## How it works

1. **Open** Chrome headed with your persistent profile
2. **Navigate** / click / fill / screenshot
3. **Captcha or block?** — asks you to solve it in the open window
4. **Keep alive** — browser stays open between turns
5. **Close** only when you say "хватит"/"close"

## Installation

```bash
# With skills CLI
npx skills add arterm-sedov/browser-handler-skill --skill browser-handler

# Or manually
ln -sf $PWD/skills/browser-handler ~/.agents/skills/browser-handler
```

## Related skills

- [web-search-skill](https://github.com/arterm-sedov/web-search-skill) — automated multi-source research
- [human-search-skill](https://github.com/arterm-sedov/human-search-skill) — cascaded search/scraping
- [document-handler-skill](https://github.com/arterm-sedov/document-handler-skill) — meta-skill routing files and URLs

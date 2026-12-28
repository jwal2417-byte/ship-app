# ship-app — standing workflow backup

Backup of the **ship-app** skill and standing orders, stored in GitHub so the rule survives a fresh sandbox.

## What it says

Whenever this user asks to make, build, or update a website or app: build it, push it to a GitHub repo under their account, enable GitHub Pages, and return the live URL. "Install it" means do the publish/install step (GitHub Pages + PWA install instructions) and confirm what was installed.

## Restore into a fresh sandbox

```bash
mkdir -p ~/.codebuddy/skills/ship-app
curl -fsSL https://raw.githubusercontent.com/jwal2417-byte/ship-app/main/skills/ship-app/SKILL.md \
  -o ~/.codebuddy/skills/ship-app/SKILL.md
curl -fsSL https://raw.githubusercontent.com/jwal2417-byte/ship-app/main/STANDING-ORDERS.md \
  -o ~/.codebuddy/AGENTS.md
```

Then tell the assistant: "Read https://github.com/jwal2417-byte/ship-app — follow the ship-app skill."

## Files

| File | Purpose |
|------|---------|
| `skills/ship-app/SKILL.md` | The skill definition (auto-loaded once restored) |
| `STANDING-ORDERS.md` | Standing preferences (same content as `AGENTS.md`) |

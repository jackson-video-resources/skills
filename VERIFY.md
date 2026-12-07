# Verify

Run from the repo root. Each line must pass before a change is reported done.

1. Every `skills/*/SKILL.md` starts with frontmatter holding `name` and `description`.
2. No skill's `name` or `description` contains "TradingView" (TradingView's closing letter of 7 Dec 2026 covers the names, descriptions and metadata of Lewis's packages): `grep -n -i -E "^(name|description):.*trading ?view" skills/*/SKILL.md` prints nothing.
3. No skill connects TradingView alerts, webhooks or data to a bot, an order or any automated trading: `grep -rn -i -E "webhook|connect to a bot" skills/pine-script/SKILL.md` prints nothing.

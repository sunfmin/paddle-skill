# paddle

A macOS Keychain-backed shell CLI for the [Paddle Billing REST API](https://developer.paddle.com/api-reference/overview). Packaged as a Claude Code [skill](https://code.claude.com/docs/en/skills); also usable standalone from your terminal.

## Why

Paddle ships an SDK and an MCP server, but no traditional CLI. This is that CLI.

- **Single file.** `scripts/paddle` is ~400 lines of bash, no build step.
- **`gh auth login`-style.** Interactive login, hidden input, browser opener, live verification.
- **Keychain storage.** Keys live in the macOS Keychain (service `paddle-cli`), not in a dotfile.
- **Sandbox ↔ Production.** Two keys can coexist. Switch default with `paddle env`, override per-call with `--env`.
- **Predictable.** Thin resource wrappers (`paddle products list`, `paddle prices create '…'`) plus a `paddle api` escape hatch for anything un-wrapped.

## Install as a Claude Code skill

From a local checkout:

```bash
npx skills add ~/Developments/paddle-skill
# or, from inside the repo:
npx skills add .
```

From GitHub, once pushed:

```bash
npx skills add <owner>/paddle-skill
```

This copies the skill into `~/.claude/skills/paddle/` so Claude Code auto-discovers it.

## Install for terminal use (optional but recommended)

Symlink the script onto your PATH so you can type `paddle` anywhere:

```bash
mkdir -p ~/.local/bin
ln -sfn "$(pwd)/scripts/paddle" ~/.local/bin/paddle
# ensure ~/.local/bin is on PATH:
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc && source ~/.zshrc

paddle --version     # 0.1.0
```

## Quick start

```bash
# 1. Authenticate against Paddle sandbox (instant, no KYC needed).
paddle auth login --env sandbox

# 2. Verify
paddle auth status
# Default environment: sandbox
#   [x] sandbox    configured
#   [ ] production not configured

# 3. Create a product
paddle products create '{"name":"Percev Pro","tax_category":"standard"}'

# 4. Create a $79/year price with a 30-day trial
paddle prices create '{
  "product_id": "pro_01abc...",
  "description": "Yearly",
  "billing_cycle": {"interval":"year","frequency":1},
  "trial_period": {"interval":"day","frequency":30},
  "unit_price": {"amount":"7900","currency_code":"USD"}
}'

# 5. Later, once KYC approves, log in to production and switch default
paddle auth login --env production
paddle env production
```

## Dependencies

- macOS (uses the built-in `security` command for Keychain access)
- `curl` (built-in)
- `jq` — `brew install jq`

## Where keys live

macOS Keychain, service `paddle-cli`:

```bash
# List entries (will prompt for login password)
security find-generic-password -s paddle-cli -a sandbox
security find-generic-password -s paddle-cli -a production

# Manually delete
paddle auth logout --env sandbox
# or
security delete-generic-password -s paddle-cli -a sandbox
```

## Full command reference

```bash
paddle help
```

## Source layout

```
.
├── SKILL.md              ← Claude Code trigger description + usage rules
├── README.md             ← this file
└── scripts/
    └── paddle            ← the CLI (bash, chmod +x)
```

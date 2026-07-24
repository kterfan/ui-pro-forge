# ui-pro-forge-cli

CLI to install UI Pro Forge skill for AI coding assistants.

## Installation

No installation required — run it directly with `npx` (always fetches the latest version):

```bash
npx ui-pro-forge-cli init --ai claude
```

## Usage

```bash
# Install for specific AI assistant
npx ui-pro-forge-cli init --ai claude      # Claude Code
npx ui-pro-forge-cli init --ai cursor      # Cursor
npx ui-pro-forge-cli init --ai windsurf    # Windsurf
npx ui-pro-forge-cli init --ai antigravity # Antigravity
npx ui-pro-forge-cli init --ai copilot     # GitHub Copilot
npx ui-pro-forge-cli init --ai kiro        # Kiro
npx ui-pro-forge-cli init --ai codex       # Codex (Skills)
npx ui-pro-forge-cli init --ai roocode     # Roo Code
npx ui-pro-forge-cli init --ai qoder       # Qoder
npx ui-pro-forge-cli init --ai gemini      # Gemini CLI
npx ui-pro-forge-cli init --ai trae        # Trae
npx ui-pro-forge-cli init --ai opencode    # OpenCode
npx ui-pro-forge-cli init --ai continue    # Continue (Skills)
npx ui-pro-forge-cli init --ai all         # All assistants

# Options
npx ui-pro-forge-cli init --offline        # Compatibility flag; installs bundled templates
npx ui-pro-forge-cli init --force          # Overwrite existing files

# Other commands
npx ui-pro-forge-cli versions              # List available versions
npx ui-pro-forge-cli update                # Update the global CLI to the latest release
```

## GitHub Authentication

GitHub's unauthenticated API allows 60 requests/hour per IP. If you hit rate limits, you can provide a GitHub Personal Access Token (PAT) to raise the limit to 5,000 requests/hour.

**Options (in order of precedence):**

```bash
# 1. Pass directly as a flag (one-off use)
npx ui-pro-forge-cli init --token ghp_yourtoken
npx ui-pro-forge-cli versions --token ghp_yourtoken
npx ui-pro-forge-cli update --token ghp_yourtoken

# 2. Set as a project-scoped environment variable (recommended)
export UI_PRO_MAX_GITHUB_TOKEN=ghp_yourtoken
npx ui-pro-forge-cli init

# 3. Fallback: GITHUB_TOKEN is also read if UI_PRO_MAX_GITHUB_TOKEN is not set
export GITHUB_TOKEN=ghp_yourtoken
npx ui-pro-forge-cli init
```

**Creating a token:** Go to <https://github.com/settings/tokens>, click **Generate new token (classic)**, and select **no scopes** — public repo access requires no permissions. Copy the token and store it as an environment secret; never hardcode it in source files.

> **Warning:** `GITHUB_TOKEN` is automatically injected by GitHub Actions with broad repo permissions. Prefer `UI_PRO_MAX_GITHUB_TOKEN` in CI to avoid accidentally attaching workflow credentials to release download requests.

## How It Works

`npx ui-pro-forge-cli init` generates assistant-specific files from the templates bundled with the installed CLI package. To get newer templates and data, update the package, then regenerate:

```bash
npx ui-pro-forge-cli update                   # updates the global CLI to the latest release
npx ui-pro-forge-cli init --ai codex --force  # regenerate skill files from the new package
```

`npx ui-pro-forge-cli update` runs `npm install -g ui-pro-forge-cli@latest` for you (it shells out to `npm` only on Windows, where `npm` is a `.cmd`). You can still run that command manually if you prefer. When the CLI is already current, `npx ui-pro-forge-cli update` just refreshes the installed skill files.

## Development

```bash
# Install dependencies
bun install

# Run locally
bun run src/index.ts --help

# Build
bun run build

# Sync bundled CLI assets from the source skill
npm run sync:assets

# Verify bundled assets are current before publishing
npm run check:assets

# Link for local testing
bun link
```

## License

CC-BY-NC-4.0

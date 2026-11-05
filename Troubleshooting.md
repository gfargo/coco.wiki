This guide covers common issues you might encounter with `coco` and their solutions. Issues are organized by category for easy navigation.

## Quick Diagnostic Commands

Before diving into specific issues, try these diagnostic commands:

```bash
# Check coco version and basic info
coco --version

# Verbose output shows detailed processing
coco commit --verbose

# Validate current configuration
coco init --scope project

# Test with minimal config
COCO_VERBOSE=true coco commit
```

## Installation & Setup Issues

### "Command Not Found: coco"

**Symptoms:** `bash: coco: command not found` or similar

**Solutions:**

```bash
# Check if installed globally
npm list -g git-coco

# If not installed, install globally
npm install -g git-coco

# Check PATH includes npm global bin
npm config get prefix
echo $PATH

# Alternative: Use npx (no installation needed)
npx git-coco@latest commit

# For project-specific installation
npm install --save-dev git-coco
npx coco commit
```

### "Permission Denied" During Installation

**Symptoms:** `EACCES: permission denied` during npm install

**Solutions:**

```bash
# Use npx instead (recommended)
npx git-coco@latest init

# Or fix npm permissions (macOS/Linux)
sudo chown -R $(whoami) $(npm config get prefix)/{lib/node_modules,bin,share}

# Or use a Node version manager
# Install nvm, then:
nvm install node
npm install -g git-coco
```

### "Module Not Found" Errors

**Symptoms:** Various module import errors

**Solutions:**

```bash
# Clear npm cache
npm cache clean --force

# Reinstall coco
npm uninstall -g git-coco
npm install -g git-coco@latest

# Check Node.js version (requires Node 16+)
node --version

# Update Node.js if needed
nvm install --lts
nvm use --lts
```

## API Key & Authentication Issues

### "No API Key Found"

**Symptoms:** `No API Key found. 🗝️🚪`

**Solutions:**

```bash
# Set via environment variable (temporary)
export OPENAI_API_KEY=sk-your-key-here
export ANTHROPIC_API_KEY=sk-ant-your-key-here

# Set via configuration file (permanent)
coco init --scope project

# Verify API key format
# OpenAI: starts with "sk-"
# Anthropic: starts with "sk-ant-"

# Test API key directly
curl -H "Authorization: Bearer $OPENAI_API_KEY" \
  https://api.openai.com/v1/models
```

### "Invalid API Key" or "Unauthorized"

**Symptoms:** 401 Unauthorized errors

**Solutions:**

```bash
# Verify API key is correct (no extra spaces/characters)
echo "$OPENAI_API_KEY" | wc -c  # Should be ~51 characters

# Check API key permissions and billing
# Visit: https://platform.openai.com/account/billing

# Regenerate API key if needed
# Visit: https://platform.openai.com/api-keys

# Test with curl
curl -H "Authorization: Bearer $OPENAI_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model":"gpt-3.5-turbo","messages":[{"role":"user","content":"test"}],"max_tokens":5}' \
  https://api.openai.com/v1/chat/completions
```

### "Rate Limited" or "Quota Exceeded"

**Symptoms:** 429 Too Many Requests or quota errors

**Solutions:**

```bash
# Check usage and billing limits
# Visit: https://platform.openai.com/account/usage

# Reduce concurrent requests
{
  "service": {
    "maxConcurrent": 1,
    "requestOptions": {
      "timeout": 60000,
      "maxRetries": 2
    }
  }
}

# Use smaller token limits
{
  "service": {
    "tokenLimit": 1024
  }
}

# Switch to different model (if quota per model)
{
  "service": {
    "model": "gpt-3.5-turbo"  // Instead of gpt-4
  }
}
```

## Git & Repository Issues

### "Not a Git Repository"

**Symptoms:** `fatal: not a git repository`

**Solutions:**

```bash
# Initialize git repository
git init

# Or navigate to existing git repository
cd /path/to/your/git/repo

# Verify you're in a git repository
git status
```

### "No Staged Changes"

**Symptoms:** `No staged changes found` or empty commit messages

**Solutions:**

```bash
# Stage your changes first
git add .

# Or stage specific files
git add file1.js file2.js

# Check what's staged
git diff --cached

# If files are already committed, make new changes
echo "// New change" >> file.js
git add file.js
```

### "Working Directory Not Clean"

**Symptoms:** Git warnings about uncommitted changes

**Solutions:**

```bash
# Stage changes you want to commit
git add .

# Or stash changes temporarily
git stash
# ... use coco ...
git stash pop

# Or commit existing changes first
git commit -m "WIP: temporary commit"
```

### Signed Commits in `coco ui`

**Symptoms:** With `commit.gpgsign=true`, a commit from the TUI used to hang on a passphrase prompt.

**What happens now:** a commit that will be signed (compose, amend, reword, fixup, and the commit workflows) runs with the terminal handed over, the way an editor does. The screen switches to your normal terminal, gpg's pinentry asks for the passphrase there, and the TUI returns when git finishes. The UI is frozen until then, hooks included.

- **Cancel the prompt:** press `Ctrl-C` at the pinentry. Signing is cancelled and coco stays open with your draft.
- **A failed commit waits for `Enter`** so you can read git's output before the screen repaints.
- **"Inappropriate ioctl for device":** gpg could not find your terminal. coco sets `GPG_TTY` for the handover when it is unset, but your shell profile should export it too: `export GPG_TTY=$(tty)`.
- **Hooks that reformat files** (prettier, black): the automatic restage-and-retry is skipped for a signed commit made this way. Re-stage the files and commit again.
- **Not covered:** cherry-pick, revert, merge and rebase also sign when `commit.gpgsign` is on. If one of them stalls on a prompt, run it in a shell.
- A GUI pinentry (such as `pinentry-mac`) needs no terminal, but the handover still flashes the screen.

### "coco hit an error and stopped this view" in `coco ui`

**Symptoms:** the workstation shows a bordered panel with an error message, a `Details:` path, and `r reload the view   q quit`.

**What happened:** something threw while the screen was being drawn. Instead of closing the session, the workstation catches it, writes the stack to a crash log, and waits for you.

- **`r`** reloads the view from scratch. Anything unsaved in it is lost, except a commit message you were composing: that is saved first, and the panel says where (`Your commit draft was saved to ...`). If the reloaded view fails straight away three times, `r` is no longer offered and only `q` works.
- **`q`** (or `Ctrl-C`) quits.
- **The crash log** is `crash-<time>.log` in `~/.cache/coco/crashes/` (or under `$XDG_CACHE_HOME/coco/crashes/`). It holds the stack, the component stack, the coco version and your platform, and nothing else: no environment, no arguments, no diffs. Files are readable by you only, and the newest ten logs and drafts are kept. Attach the log when you report the problem.

A failure in a workflow that nothing handled (a push that fails in the background, say) does not stop the workstation: it appears on the status line as an error with the same `details:` path. A crash that cannot be recovered from (an exception thrown from a key handler or a timer) still closes the workstation, but it now prints `coco crashed. Details: <path>` and writes the same log, so the stack no longer needs `--verbose`.

## Forge CLI Issues (GitHub / GitHub Enterprise / GitLab)

`coco prs`, `coco issues`, `coco pr create`, and the `coco ui` triage views drive an external forge
CLI. Coco [auto-detects the forge](https://github.com/gfargo/coco/wiki/Multi-Forge-Support) from the
git remote host and uses `gh` for GitHub / GitHub Enterprise and `glab` for GitLab.

### "`gh` Not Installed" or "Not Authenticated" (GitHub / GitHub Enterprise)

**Symptoms:** triage views show an empty state, or `coco prs` / `coco pr create` report the `gh` CLI
is missing or unauthenticated.

**Solutions:**

```bash
# Install the GitHub CLI — https://cli.github.com/
brew install gh          # macOS
# See the site for Windows / Linux package instructions

# Authenticate
gh auth login

# Verify
gh auth status
```

### "`glab` Not Installed" or "Not Authenticated" (GitLab)

**Symptoms:** on a GitLab remote, triage views show an empty state, or `coco prs` / `coco issues` /
`coco pr create` report the `glab` CLI is missing or unauthenticated.

**Solutions:**

```bash
# Install the GitLab CLI — https://gitlab.com/gitlab-org/cli
brew install glab        # macOS
# See the project page for Windows / Linux package instructions

# Authenticate
glab auth login

# Verify
glab auth status
```

### "Wrong Forge Detected" / Self-Hosted Vanity Host

**Symptoms:** a self-hosted remote (e.g. `git.acme.com`) isn't recognized as GitHub or GitLab.

**Solutions:**

Map the host explicitly with the [`forgeHosts`](https://github.com/gfargo/coco/wiki/Config-Overview#forgehosts--self-hosted-forge-mapping)
config key:

```json
{
  "forgeHosts": {
    "git.acme.com": "gitlab"
  }
}
```

Hosts whose name already contains `github` or `gitlab` are detected automatically and need no entry.

## Package Manager Compatibility

### pnpm ES Module Issues

**Symptoms:** `Directory import ... is not supported resolving ES modules`

**Solutions:**

```bash
# Update commitlint packages to latest
pnpm add -D @commitlint/config-conventional@latest @commitlint/cli@latest

# Or disable commitlint validation temporarily
coco commit --no-conventional

# Or use npm/yarn instead for coco
npm install -g git-coco
```

### Yarn PnP (Plug'n'Play) Issues

**Symptoms:** Module resolution errors with Yarn PnP

**Solutions:**

```bash
# Install coco globally instead of in project
npm install -g git-coco

# Or use npx
npx git-coco@latest commit

# Or disable PnP for this project
echo 'nodeLinker: node-modules' >> .yarnrc.yml
yarn install
```

## Conventional Commits & Commitlint Issues

### "Commit Message Validation Failed"

**Symptoms:** Commitlint validation errors

**Solutions:**

```bash
# Check commitlint configuration
cat .commitlintrc.json
# or
cat commitlint.config.js

# Test commitlint directly
echo "feat: test message" | npx commitlint

# Update commitlint packages
npm install --save-dev @commitlint/config-conventional@latest @commitlint/cli@latest

# Disable validation temporarily
coco commit --no-conventional

# Use interactive mode to edit message
coco commit -i
```

### "Invalid Conventional Commit Format"

**Symptoms:** Messages don't follow conventional commits format

**Solutions:**

```bash
# Enable conventional commits mode
coco commit --conventional

# Or set in configuration
{
  "conventionalCommits": true
}

# Check valid commit types
# feat, fix, docs, style, refactor, perf, test, build, ci, chore, revert

# Example valid formats:
# feat: add new feature
# fix(auth): resolve login issue
# feat!: breaking change
```

### "Commitlint Config Not Found"

**Symptoms:** Commitlint not detecting configuration

**Solutions:**

```bash
# Create commitlint config file
echo 'module.exports = {extends: ["@commitlint/config-conventional"]}' > commitlint.config.js

# Or JSON format
echo '{"extends": ["@commitlint/config-conventional"]}' > .commitlintrc.json

# Install required packages
npm install --save-dev @commitlint/config-conventional @commitlint/cli

# Verify configuration
npx commitlint --help-config
```

## AI Model & Generation Issues

### "Model Not Available" or "Model Not Found"

**Symptoms:** Errors about unavailable models

**Solutions:**

```bash
# Check available models for your provider
# OpenAI models: gpt-4o, gpt-4o-mini, gpt-4-turbo, gpt-3.5-turbo
# Anthropic models: claude-sonnet-4-6, claude-haiku-4-5

# Update to supported model
{
  "service": {
    "model": "gpt-4o"  // Use current model name
  }
}

# For Ollama, pull the model first
ollama pull qwen2.5-coder:7b
```

### "Request Timeout" or "Connection Issues"

**Symptoms:** Network timeouts or connection errors

**Solutions:**

```bash
# Increase timeout settings
{
  "service": {
    "requestOptions": {
      "timeout": 120000,  // 2 minutes
      "maxRetries": 3
    }
  }
}

# Check internet connection
curl -I https://api.openai.com

# Check firewall/proxy settings
# Corporate networks may block AI APIs

# For Ollama, check service is running
curl http://localhost:11434/api/version
```

### Stuck on "Consolidating Diffs"

**Symptoms:** `coco commit` sits on "Pre-processing large files" or "Consolidating Diffs" for a long time with no output.

**Cause:** A summarization call to the provider is stalled (a dropped connection, an overloaded endpoint, or a very slow model).

**What coco does:** Each summarization call times out after 120 seconds on hosted providers and is retried up to 3 times with backoff. The spinner shows progress as `(done/total)`. Ollama has no default timeout, because large local models can legitimately take minutes per call.

**Solutions:**

```json
{
  "service": {
    "requestOptions": {
      "timeout": 30000
    }
  }
}
```

- Lower `timeout` to fail faster on a flaky connection, or raise it for a slow reasoning model.
- Use `--noDiff` to send only the `git status` file list and skip summarization entirely.
- Stage fewer files at a time. Summarization only runs when the staged diff exceeds `service.tokenLimit`.

### "Poor Quality Commit Messages"

**Symptoms:** Generic or unhelpful commit messages

**Solutions:**

```bash
# Add more context
coco commit --additional "Fixes user login timeout issue"

# Include previous commits for context
coco commit --with-previous-commits 3

# Use interactive mode to edit
coco commit -i

# Ignore irrelevant files
coco commit --ignored-files "*.lock" --ignored-extensions ".map"

# Try different model
{
  "service": {
    "model": "gpt-4o",  // Instead of gpt-3.5-turbo
    "temperature": 0.3  // Lower for more consistent output
  }
}
```

### "JSON Parsing Errors"

**Symptoms:** Errors parsing AI response as JSON

**Solutions:**

```bash
# Enable verbose mode to see raw response
coco commit --verbose

# Increase parsing attempts for Ollama
{
  "service": {
    "maxParsingAttempts": 5  // Higher for local models
  }
}

# Try different model (some are more reliable)
{
  "service": {
    "model": "gpt-4o"  // More reliable than older models
  }
}

# Check if using latest coco version
npm update -g git-coco
```

## Agent CLI and MCP Issues

For the complete request schema, client setup, safety model, and error-code reference, see
[Agent CLI and MCP](https://github.com/gfargo/coco/wiki/Agent-CLI-and-MCP).

### "MCP Server Shows No Tools" or Fails to Start

**Solutions:**

```bash
# Verify the binary and repository outside the MCP client
command -v coco
git -C /absolute/path/to/repository rev-parse --show-toplevel
coco mcp --repo /absolute/path/to/repository
```

Use absolute paths in the client's stdio configuration, then reconnect the server. If the client
advertises filesystem roots, ensure the repository is inside an allowed root.

### `REPOSITORY_OUTSIDE_ROOT` or `REPOSITORY_MISMATCH`

One MCP process is bound to one normalized Git root. Add that repository to the client's workspace
roots, omit `repo` from individual tool inputs, or configure a separate server process for each
repository.

### `UNSAFE_SOURCE` or `UNSAFE_OPTION`

MCP will not inspect a worktree in a way that can invoke repository-defined clean filters, and it
never enables repository-defined prompts or executable commitlint configuration. Use staged
changes, a branch/range, or supply a patch/summary. Only the one-shot agent CLI can explicitly set
`trustRepositoryConfig: true` for a trusted repository.

### `INVALID_INPUT`, `CONTEXT_TOO_LARGE`, or Empty Agent Output

Print the current protocol-v1 schema and validate the JSON before invoking the operation:

```bash
coco agent schema --task review > review-schema.json
jq . request.json
```

Unknown fields are rejected. Supplied context is capped at 2 MiB; consolidate large changes into a
summary plus affected-file list.

### Local Usage Analytics for Agent/MCP Calls

Machine transports do not prompt or change preferences. They honor an existing `telemetry.usage`
setting or `COCO_USAGE_LOG`. Review metadata-only records by task/model/surface/repo with
`coco doctor --cost`; disable with `COCO_USAGE_LOG=0`; delete with `coco doctor --clear`. Prompts,
diffs, source code, generated responses, and API keys are never recorded.

## Performance Issues

### "Slow Response Times"

**Symptoms:** Long wait times for commit generation

**Solutions:**

```bash
# Reduce token limits
{
  "service": {
    "tokenLimit": 1024  // Instead of 4096
  }
}

# Ignore large/irrelevant files
{
  "ignoredFiles": ["dist/*", "node_modules/*", "*.lock"],
  "ignoredExtensions": [".map", ".min.js", ".bundle.js"]
}

# Use faster model
{
  "service": {
    "model": "gpt-3.5-turbo"  // Faster than gpt-4
  }
}

# For Ollama, use smaller model
ollama pull qwen2.5-coder:3b  # Instead of 7b or larger
```

### "High Memory Usage"

**Symptoms:** System slowdown or out-of-memory errors

**Solutions:**

```bash
# Ignore large files and directories
{
  "ignoredFiles": [
    "node_modules/**",
    "dist/**", 
    "build/**",
    "*.{jpg,png,gif,pdf,zip}"
  ]
}

# Use --no-diff for very large changesets
coco commit --no-diff

# For Ollama, use appropriate model size for your RAM
# 8GB RAM: use 3b models
# 16GB RAM: use 7b models
# 32GB+ RAM: use 14b+ models
```

## Configuration Issues

### "Configuration Not Loading"

**Symptoms:** Settings not being applied

**Solutions:**

```bash
# Check configuration priority order:
# 1. Command line flags (highest)
# 2. Environment variables
# 3. .coco.config.json (project)
# 4. .gitconfig
# 5. XDG config (lowest)

# Verify config file syntax
cat .coco.config.json | jq .  # Should parse without errors

# Check environment variables
env | grep COCO

# Test with explicit config
coco commit --verbose --mode interactive
```

### "Invalid Configuration Schema"

**Symptoms:** Configuration validation errors

**Solutions:**

```bash
# Validate JSON syntax
cat .coco.config.json | jq .

# Check against schema
# Visit: https://git-co.co/schema.json

# Regenerate config with wizard
coco init --scope project

# Common fixes:
{
  "$schema": "https://git-co.co/schema.json",
  "service": {
    "provider": "openai",  // Must be: openai, anthropic, or ollama
    "model": "gpt-4o",     // Must be valid model name
    "authentication": {
      "type": "APIKey",    // Must be: APIKey, OAuth, or None
      "credentials": {
        "apiKey": "sk-..."
      }
    }
  }
}
```

## Environment-Specific Issues

### Windows-Specific Issues

**Symptoms:** Path or permission issues on Windows

**Solutions:**

```bash
# Use PowerShell or Command Prompt as Administrator
# Install with npm (not yarn) on Windows

# For WSL users
wsl --install
# Then install coco inside WSL

# Path issues
npm config get prefix
# Add to PATH in System Environment Variables

# Use npx to avoid installation issues
npx git-coco@latest commit
```

### macOS-Specific Issues

**Symptoms:** Permission or Gatekeeper issues

**Solutions:**

```bash
# Allow Terminal full disk access
# System Preferences > Security & Privacy > Privacy > Full Disk Access

# Install Xcode Command Line Tools
xcode-select --install

# Use Homebrew for Node.js
brew install node
npm install -g git-coco
```

### Linux-Specific Issues

**Symptoms:** Permission or dependency issues

**Solutions:**

```bash
# Install Node.js via package manager
curl -fsSL https://deb.nodesource.com/setup_lts.x | sudo -E bash -
sudo apt-get install -y nodejs

# Fix npm permissions
mkdir ~/.npm-global
npm config set prefix '~/.npm-global'
echo 'export PATH=~/.npm-global/bin:$PATH' >> ~/.bashrc
source ~/.bashrc

# Install coco
npm install -g git-coco
```

## Getting Additional Help

### Enable Debug Mode

```bash
# Maximum verbosity
COCO_VERBOSE=true coco --verbose commit

# Debug specific components
DEBUG=coco:* coco commit  # If debug logging is implemented
```

### Collect Diagnostic Information

```bash
# System information
node --version
npm --version
git --version
coco --version

# Configuration
coco init --scope project  # Shows current config

# Test basic functionality
echo "test" > test.txt
git add test.txt
coco commit --verbose
```

### Report Issues

When reporting issues, include:

1. **System information** (OS, Node.js version, package manager)
2. **Coco version** (`coco --version`)
3. **Configuration** (sanitized, remove API keys)
4. **Error messages** (full error output)
5. **Steps to reproduce** (minimal example)
6. **Expected vs actual behavior**

**GitHub Issues:** https://github.com/gfargo/coco/issues
**Discord Community:** https://discord.gg/KGu9nE9Ejx

### Emergency Workarounds

If coco is completely broken:

```bash
# Use without installation
npx git-coco@latest commit

# Generate commit manually with AI
curl -X POST https://api.openai.com/v1/chat/completions \
  -H "Authorization: Bearer $OPENAI_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "gpt-3.5-turbo",
    "messages": [{"role": "user", "content": "Generate a commit message for: $(git diff --cached)"}],
    "max_tokens": 100
  }'

# Fallback to manual commits
git commit -m "fix: manual commit while debugging coco"
```

Remember: Most issues can be resolved by updating to the latest version, checking configuration, and ensuring proper API key setup. When in doubt, try the setup wizard: `coco init`
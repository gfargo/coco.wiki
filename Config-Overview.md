# Configuration Overview

Coco's configuration controls AI provider settings, output behavior, file filtering, and more. It can be defined in multiple locations, each with a specific priority.

## Configuration Priority

`coco` merges configuration from multiple sources. Higher-priority sources override lower ones:

1. **Command Line Flags** — highest priority, useful for one-off changes
2. **Environment Variables** — `COCO_*` prefixed variables (see below)
3. **Project Config** — `.coco.json` or `.coco.config.json` in your project root
4. **Git Profile** — `[coco]` section in `~/.gitconfig`
5. **XDG Config** — `$XDG_CONFIG_HOME/coco/config.json` (defaults to `~/.config/coco/config.json`)
6. **Built-in Defaults** — sensible defaults for all settings

Run `coco doctor` to see which sources are active and where your config is loaded from.

### Project Config Filename

Coco looks for `.coco.json` first, then falls back to `.coco.config.json` for backward
compatibility. New projects should use `.coco.json` — it's shorter and follows the dotfile
convention. Both filenames work identically.

## Configuration Options

### Core Settings

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `mode` | `"stdout"` \| `"interactive"` | `"stdout"` | Output destination for generated results |
| `verbose` | `boolean` | `false` | Enable verbose logging |
| `defaultBranch` | `string` | `"main"` | Default git branch for the repository |
| `forgeHosts` | `Record<string, "github" \| "gitlab">` | `{}` | Map self-hosted git remote hosts to a forge when the hostname can't be auto-detected (see below) |

#### `forgeHosts` — self-hosted forge mapping

Coco's [forge-aware](https://github.com/gfargo/coco/wiki/Multi-Forge-Support) commands (`coco prs`,
`coco issues`, `coco pr create`, and the `coco ui` triage views) auto-detect the forge from the git
remote host: `github.com` → GitHub; `gitlab.com` and any host containing `gitlab` → GitLab; any host
containing `github` → GitHub Enterprise.

Self-hosted instances on a **vanity hostname** that contains neither word (e.g. `git.acme.com`)
can't be auto-detected. Map them explicitly with `forgeHosts` — keys are hostnames, values are
`"github"` or `"gitlab"`:

```json
{
  "forgeHosts": {
    "git.acme.com": "gitlab",
    "code.internal.example": "github"
  }
}
```

A `"github"` mapping uses `gh` (with GitHub Enterprise host config); a `"gitlab"` mapping uses
`glab`. Hosts that already contain `github` or `gitlab` don't need an entry.

### Conventional Commits

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `conventionalCommits` | `boolean` | `false` | Generate commit messages in Conventional Commits format |
| `includeBranchName` | `boolean` | `true` | Include current branch name in commit prompt for context |
| `openInEditor` | `boolean` | `false` | Open commit message in editor for editing before proceeding |

### File Processing

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `ignoredFiles` | `string[]` | `["package-lock.json", ".gitignore", ".ignore"]` | File paths or patterns to ignore (uses minimatch) |
| `ignoredExtensions` | `string[]` | `[".map", ".lock"]` | File extensions to ignore during processing |

### AI Prompts

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `prompt` | `string` | - | Custom prompt text for generating results |
| `summarizePrompt` | `string` | - | Custom prompt for summarizing large files |

### Auto-Fix

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `autoFixTool` | `string` | - | AI CLI tool for auto-fixing review issues (e.g. `"codex"`, `"claude"`, `"gemini"`). When unset, auto-fix is disabled. |
| `autoFixToolOptions` | `Record<string, string>` | - | Extra flags passed to the auto-fix CLI tool. Keys are flag names without leading dashes. |

Example:

```json
{
  "autoFixTool": "codex",
  "autoFixToolOptions": {
    "model": "o4-mini",
    "approval-mode": "auto-edit"
  }
}
```

### Interactive Log TUI

The `logTui` object configures the full-screen `coco log -i` experience.

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `logTui.theme.preset` | one of 109 presets (108 color themes + `"monochrome"`, 29 light) — e.g. `"catppuccin"`, `"gruvbox"`, `"dracula"`, `"nord"`, `"tokyo-night"`, `"monochrome"` ([full list](https://coco.griffen.codes/docs/themes)) | `"default"` | Theme preset shared by the interactive log TUI (`coco log -i`) and the `coco ui` workstation. The `--theme <preset>` flag overrides it. |
| `logTui.theme.borderStyle` | `"round"` \| `"single"` \| `"classic"` | `"round"` | Panel border style, with `classic` used for ASCII-friendly terminals |
| `logTui.theme.ascii` | `boolean` | auto-detected | Force ASCII-compatible borders |
| `logTui.theme.colors` | `object` | preset values | Semantic color token overrides |
| `logTui.idleTips` | `boolean` | `false` | Rotate short usage tips through the status line after ~10s of idle. Off by default so the status line stays quiet for users who prefer minimal chrome; flip on if you're new to the chord model and want the prompts. |
| `logTui.dateBucketing` | `boolean` | `true` | Group adjacent commits in the history view under shared section headers (`── Today ──`, `── Yesterday ──`, `── April 2026 ──`) and drop the per-row date column. On by default — gives stronger temporal orientation at a glance and frees cells for the commit subject. Set to `false` for the legacy per-row date column. Bucketing always suppresses itself while a search filter is active (results aren't chronological), regardless of this setting. |

Example:

```json
{
  "logTui": {
    "theme": {
      "preset": "catppuccin",
      "borderStyle": "round",
      "colors": {
        "accent": "#89b4fa",
        "focusBorder": "#89dceb",
        "selection": "#45475a"
      }
    },
    "idleTips": true,
    "dateBucketing": true
  }
}
```

`NO_COLOR=1` overrides color settings and keeps the TUI readable in monochrome. Terminals such as `TERM=dumb` use the ASCII-safe rendering path.

### Local usage stats (`telemetry.usage`)

`coco` can keep a local, cross-run record of AI usage to power [`coco doctor --cost`](https://github.com/gfargo/coco/wiki/Command-Reference#coco-doctor---cost). The ledger is a plain JSONL file under your cache directory (`$XDG_CACHE_HOME/coco/usage.jsonl`, default `~/.cache/coco/usage.jsonl`) and holds metadata only — a timestamp, the command and dynamic-model task, the provider and model, a prompt-token estimate, the call latency, and a readable `owner/repo` identifier. It records **no prompt, diff, or code content, and never leaves your machine.**

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `telemetry.usage` | `boolean` | `false` | Keep the local usage ledger. Set on the first interactive run or by `coco init`, and stored per machine. |

**Recording is opt-out as of `0.69`.** The first time you run a command on an interactive terminal with no preference set anywhere, coco turns recording on, saves the choice to your global config, and prints a one-time notice. Non-interactive and CI runs stay off, so piped commands and pipelines are never opted in. The preference lives **per machine** in the global config (`$XDG_CONFIG_HOME/coco/config.json`), not in a shared project config, so cloning a repo cannot flip a collaborator's recording on.

Enablement resolves in this order:

1. The **`COCO_USAGE_LOG`** environment variable wins either way — a path, `1`, or `true` forces recording on; `0` or `false` forces it off.
2. Otherwise **`telemetry.usage`** decides.
3. Otherwise recording is off.

To opt out, run `coco init`, set `telemetry.usage: false`, or set `COCO_USAGE_LOG=0`. To wipe the ledger, run `coco doctor --clear`. The ledger is capped at 5 MB and rotated automatically (oldest records dropped first), so it stays bounded on long-lived installs.

```json
{
  "telemetry": {
    "usage": true
  }
}
```

### Service Configuration

The `service` object configures the AI provider and model settings:

#### Service Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `service.provider` | `"openai"` \| `"anthropic"` \| `"ollama"` \| `"gemini"` \| `"mistral"` \| `"azure"` \| `"bedrock"` \| `"deepseek"` \| `"groq"` \| `"xai"` \| `"together"` \| `"fireworks"` \| `"openrouter"` \| `"lmstudio"` \| `"vllm"` | - | AI provider to use |
| `service.model` | `string` \| `"dynamic"` | - | Model name, or `"dynamic"` for task-based routing |
| `service.tokenLimit` | `number` | `4096` | Maximum tokens per request (default raised from `2048` to match the canonical service configs in `langchain/utils.ts`) |
| `service.temperature` | `number` | `0.4` | Randomness (0.0–1.0). Lower is more deterministic. |
| `service.maxConcurrent` | `number` | `6` | Maximum concurrent requests |
| `service.minTokensForSummary` | `number` | `400` | Minimum token count for a file group to be eligible for summarization |
| `service.maxFileTokens` | `number` | 25% of `tokenLimit` | Maximum tokens for a single file diff before pre-summarization |
| `service.maxParsingAttempts` | `number` | `3` | Maximum schema parsing retry attempts (increase for Ollama) |
| `service.baseURL` | `string` | provider default | Custom base URL for OpenAI-compatible APIs (e.g. OpenRouter, Azure) |
| `service.endpoint` | `string` | `http://localhost:11434` | Ollama server URL (Ollama only) |
| `service.promptCache` | `boolean` | `false` | Enable server-side prompt caching (Anthropic today; OpenAI/Azure cache automatically). Reduces cost on repeated stable prefixes. Silently ignored on unsupported providers. |
| `service.reasoningEffort` | `"minimal"` \| `"low"` \| `"medium"` \| `"high"` | provider default | Reasoning/thinking effort for providers with graded reasoning (OpenAI, Azure, Gemini, Anthropic). Trades cost/latency for answer quality. Silently ignored on other providers. |
| `service.authentication` | `object` | - | Authentication config (see below) |
| `service.requestOptions.timeout` | `number` | `120000` (hosted providers), none (Ollama) | Per-call timeout in milliseconds. Applies to every provider, including diff summarization calls. A timed-out summarization call is retried with backoff (1s, 2s, 4s) before it counts as failed. Also settable with `COCO_SERVICE_REQUEST_OPTIONS_TIMEOUT`. |
| `service.requestOptions.maxRetries` | `number` | - | Maximum request retries |
| `service.fields` | `object` | - | Provider-specific extra options forwarded to the LangChain client |

#### OpenAI-Compatible Provider Presets (0.85+)

Eight new provider identifiers share the OpenAI chat-completions contract: `deepseek`, `groq`, `xai`, `together`, `fireworks`, `openrouter`, `lmstudio`, `vllm`. Each has a default `baseURL` and env-var for the API key, so you can switch providers by changing `service.provider` and `service.model` without manually setting `baseURL`.

```json
{
  "service": {
    "provider": "groq",
    "model": "llama-3.3-70b-versatile",
    "authentication": { "type": "APIKey", "credentials": { "apiKey": "" } }
  }
}
```

Or via environment variable: `GROQ_API_KEY`, `DEEPSEEK_API_KEY`, `XAI_API_KEY`, `TOGETHER_API_KEY`, `FIREWORKS_API_KEY`, `OPENROUTER_API_KEY`. `lmstudio` and `vllm` default to localhost and need no key.

`coco init` offers these as selectable presets. See also [Using OpenRouter](https://github.com/gfargo/coco/wiki/Using-OpenRouter).

#### Budget and Cost Tracking (0.85+)

A monthly spend guardrail checked against the local usage ledger:

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `telemetry.budget.monthlyUsd` | `number` | unset (disabled) | Monthly estimated-spend cap in USD. Leave unset to disable. `0` means "warn on any priced spend". |
| `telemetry.budget.warnAtPercent` | `number` | `80` | Percentage of `monthlyUsd` at or above which `coco doctor` warns |

This is **advisory only**: coco never blocks or throttles a call because of it. The check is a no-op unless usage recording is enabled (`telemetry.usage` or `COCO_USAGE_LOG`), since there's no ledger to sum.

```json
{
  "telemetry": {
    "usage": true,
    "budget": {
      "monthlyUsd": 25,
      "warnAtPercent": 80
    }
  }
}
```

`coco doctor --cost` now reports dollar-denominated estimated cost per task and model, using per-model pricing data (as of 2026-07) covering OpenAI, Anthropic, Google, and Mistral.

#### Opt-in Fast Paths (lossy)

The diff-condensing pipeline ships several **lossless** optimizations on by default — content-hash cache, trivial-shape skip for pure additions / deletions / renames / binary diffs, sort discipline, rate-limit retries. None of these change the output detail; they just avoid redundant work.

It also includes a **structural-diff fast path**: for supported languages, a parser extracts a symbol-level summary of the change (added/removed/modified functions, classes, etc.) instead of always sending the diff to the LLM. The supported languages are TypeScript / JavaScript, Python, Rust, Go, **Java, C / C++, C#, Ruby, and PHP**. This is lossless and on by default; unsupported file types fall back to the normal LLM summary.

`service.fastPath` exposes **opt-in lossy** optimizations that trade summary detail for speed. They are off by default. When you enable one, you accept that final commit messages on the affected file shapes may be blander than LLM-generated summaries — the templated extract names structural changes only.

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `service.fastPath.markdown` | `boolean` | `false` | Replace the LLM summary with a templated heading extract for `.md` / `.mdx` / `.markdown` modification diffs that have clear heading-level structural changes. Diffs without structural signals (paragraph-only edits) still go to the LLM regardless. |

When to enable `fastPath.markdown`:

- You commit doc changes frequently and want the speed win on docs-shaped commits.
- Your downstream commit-message style for docs is naturally structural (e.g. "docs: update OAuth section") and doesn't lean on LLM-generated detail.
- You're running on a slow / rate-limited model and the latency saved per markdown file is worth the loss in summary nuance.

When to leave it off (default):

- You want commit messages on doc commits to retain LLM-generated detail like "expanded the OAuth section with PKCE examples and clarified rate-limit behavior."
- Your team uses doc commit messages for changelogs or audit trails.

```json
{
  "service": {
    "provider": "openai",
    "model": "gpt-4.1-nano",
    "fastPath": {
      "markdown": true
    }
  }
}
```

The templated summary format looks like:

```
Updated markdown `docs/configuration.md`. new sections: Authentication, Rate limits. updated sections: Setup. +85/-12 lines.
```

#### Dynamic Model Routing

When `service.model` is set to `"dynamic"`, Coco selects a task-appropriate model automatically.
See [Dynamic Model Routing](https://github.com/gfargo/coco/wiki/Dynamic-Model-Routing) for the full guide.

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `service.dynamicModelPreference` | `"cost"` \| `"balanced"` \| `"quality"` | `"balanced"` | Default routing preference |
| `service.dynamicModels` | `object` | provider defaults | Per-task model overrides |

Supported task keys: `summarize`, `commit`, `commitSplit`, `changelog`, `review`, `recap`, `repair`, `largeDiff`.

```json
{
  "service": {
    "provider": "openai",
    "model": "dynamic",
    "dynamicModelPreference": "balanced",
    "dynamicModels": {
      "summarize": "gpt-4.1-nano",
      "commit": "gpt-4.1-mini",
      "commitSplit": "gpt-4.1",
      "review": "gpt-4.1"
    }
  }
}
```

#### Authentication

Three authentication types are supported:

| Type | Use case | Required fields |
|------|----------|-----------------|
| `APIKey` | OpenAI, Anthropic, OpenRouter | `credentials.apiKey` |
| `OAuth` | OAuth-based providers | `credentials.clientId`, `credentials.clientSecret`, `credentials.token` |
| `None` | Ollama (local) | none |

#### Provider Examples

**OpenAI Configuration:**
```json
{
  "service": {
    "provider": "openai",
    "model": "gpt-4o",
    "tokenLimit": 2048,
    "temperature": 0.4,
    "maxConcurrent": 6,
    "authentication": {
      "type": "APIKey",
      "credentials": {
        "apiKey": "sk-..."
      }
    },
    "requestOptions": {
      "timeout": 30000,
      "maxRetries": 3
    },
    "maxParsingAttempts": 3,
    "fields": {
      "topP": 1.0,
      "frequencyPenalty": 0.0,
      "presencePenalty": 0.0
    }
  }
}
```

**OpenAI via OpenRouter:**
```json
{
  "service": {
    "provider": "openai",
    "model": "anthropic/claude-sonnet-4.6",
    "baseURL": "https://openrouter.ai/api/v1",
    "authentication": {
      "type": "APIKey",
      "credentials": {
        "apiKey": "sk-or-v1-..."
      }
    }
  }
}
```

**Anthropic Configuration:**
```json
{
  "service": {
    "provider": "anthropic",
    "model": "claude-haiku-4-5-20251001",
    "tokenLimit": 4096,
    "temperature": 0.4,
    "authentication": {
      "type": "APIKey",
      "credentials": {
        "apiKey": "sk-ant-..."
      }
    },
    "fields": {
      "maxTokens": 2048
    }
  }
}
```

**Ollama Configuration:**
```json
{
  "service": {
    "provider": "ollama",
    "model": "qwen2.5-coder:7b",
    "endpoint": "http://localhost:11434",
    "tokenLimit": 2048,
    "temperature": 0.4,
    "authentication": {
      "type": "None"
    },
    "fields": {
      "numCtx": 4096,
      "numPredict": 2048
    }
  }
}
```

**Gemini Configuration:**
```json
{
  "service": {
    "provider": "gemini",
    "model": "gemini-2.5-flash",
    "tokenLimit": 4096,
    "temperature": 0.4,
    "authentication": {
      "type": "APIKey",
      "credentials": {
        "apiKey": "..."
      }
    }
  }
}
```

The API key may also come from the `GEMINI_API_KEY` or `GOOGLE_API_KEY` environment variable.

**Mistral Configuration:**
```json
{
  "service": {
    "provider": "mistral",
    "model": "mistral-small-latest",
    "tokenLimit": 4096,
    "temperature": 0.4,
    "authentication": {
      "type": "APIKey",
      "credentials": {
        "apiKey": "..."
      }
    }
  }
}
```

The API key may also come from the `MISTRAL_API_KEY` environment variable.

**Azure OpenAI Configuration:**

Native Azure OpenAI. The model id reuses the OpenAI model ids; routing is done through your
Azure deployment via the `instanceName`, `deploymentName`, and `apiVersion` service fields.

```json
{
  "service": {
    "provider": "azure",
    "model": "gpt-4o",
    "instanceName": "my-azure-resource",
    "deploymentName": "gpt-4o-deployment",
    "apiVersion": "2024-08-01-preview",
    "authentication": {
      "type": "APIKey",
      "credentials": {
        "apiKey": "..."
      }
    }
  }
}
```

The API key may also come from the `AZURE_OPENAI_API_KEY` environment variable.

**AWS Bedrock Configuration:**

Bedrock authenticates through the **AWS credential chain** rather than an API key — there is no
`authentication` block. Provide `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY` / `AWS_REGION` in the
environment, or set explicit `accessKeyId` / `secretAccessKey` / `region` in the service config.
Model ids are free-form Bedrock model identifiers.

```json
{
  "service": {
    "provider": "bedrock",
    "model": "anthropic.claude-sonnet-4-6",
    "region": "us-east-1",
    "accessKeyId": "AKIA...",
    "secretAccessKey": "..."
  }
}
```

When the credentials are already in the environment (`AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`,
`AWS_REGION`), the `region` / `accessKeyId` / `secretAccessKey` fields can be omitted entirely.

#### Supported Models

Coco's diff-condensing pipeline is bounded summarization (input: a diff, output: 1-3 sentences). The fast / cheap tier of each provider is the right default for it; the larger models are worth picking only when summary quality is more important than latency or cost.

**OpenAI Models:**
- `gpt-4.1-nano` (default — fastest / cheapest in the GPT-4.1 line)
- `gpt-4.1-mini`, `gpt-4.1` (step up if you want richer summaries)
- `gpt-4o`, `gpt-4o-mini` (older but still solid)
- `gpt-4-turbo`, `gpt-4`, `gpt-3.5-turbo` (legacy — pin only if you have a reason)

**Anthropic Models:**
- `claude-haiku-4-5-20251001` (default — current fast tier; right pick for diff condensing)
- `claude-haiku-4-5`, `claude-sonnet-4-6`, `claude-opus-4-7` (current generation; pick the bigger model when quality matters more than speed)
- `claude-sonnet-4-0` (earlier 4.x line)
- `claude-3-7-sonnet-latest`, `claude-3-5-sonnet-latest`, `claude-3-5-haiku-latest`, `claude-3-opus-20240229`, `claude-3-sonnet-20240229`, `claude-3-haiku-20240307` (pre-4.x, kept for back-compat)

**Ollama Models:**
- `qwen2.5-coder:7b` (recommended for code)
- `llama3.1:8b` (recommended general purpose)
- `deepseek-r1:8b`, `deepseek-r1:32b`
- `codellama:7b`, `codellama:13b`, `codellama:34b`
- `llama3.2:1b`, `llama3.2:3b`
- And many more (see `src/lib/langchain/types.ts` for the full list)

**Gemini Models:**
- `gemini-2.5-pro`, `gemini-2.5-flash`, `gemini-2.5-flash-lite`
- `gemini-2.0-flash`
- `gemini-1.5-pro`, `gemini-1.5-flash`

**Mistral Models:**
- `mistral-large-latest`, `mistral-medium-latest`, `mistral-small-latest`
- `codestral-latest`
- `ministral-8b-latest`, `ministral-3b-latest`
- `open-mistral-nemo`

**Azure OpenAI Models:**
- Reuses the OpenAI model ids above (the actual model is selected by your Azure deployment).

**AWS Bedrock Models:**
- Free-form Bedrock model identifiers, e.g. `anthropic.claude-sonnet-4-6`.

> **Picking a model for `coco`:** the diff-condensing pipeline doesn't reason or chain-of-thought; it summarizes. Default to your provider's fast tier and step up only when you've eyeballed a few generated commits and decided the quality isn't there. The defaults change over time as providers refresh their lineups — the values shipped in `src/lib/langchain/utils.ts` are the current recommendations.

## Config Management

The `coco init` command simplifies the process of generating and updating your config file. When you run `coco init`, you'll be guided through an interactive setup process where you can customize your installation. This command can:

- Create a new config file in your chosen location
- Update an existing config with new settings
- Help you manage configurations across different scopes (global or project-specific)
- Set up AI provider authentication
- Configure conventional commits and commitlint integration

## Configuration Examples

### Complete Project Configuration

Here's an example of a comprehensive `.coco.json` file:

```json
{
  "$schema": "https://git-co.co/schema.json",
  "mode": "interactive",
  "verbose": false,
  "conventionalCommits": true,
  "includeBranchName": true,
  "openInEditor": false,
  "defaultBranch": "main",
  "logTui": {
    "theme": {
      "preset": "catppuccin",
      "borderStyle": "round"
    }
  },
  "ignoredFiles": [
    "package-lock.json",
    "yarn.lock",
    "pnpm-lock.yaml",
    "dist/*",
    "build/*",
    "node_modules/*"
  ],
  "ignoredExtensions": [
    ".map",
    ".lock",
    ".min.js",
    ".min.css"
  ],
  "service": {
    "provider": "openai",
    "model": "gpt-4o",
    "tokenLimit": 4096,
    "temperature": 0.3,
    "maxConcurrent": 6,
    "authentication": {
      "type": "APIKey",
      "credentials": {
        "apiKey": "sk-..."
      }
    },
    "requestOptions": {
      "timeout": 60000,
      "maxRetries": 3
    },
    "maxParsingAttempts": 3
  }
}
```

### Git Configuration

You can also set `coco` configurations in your `.gitconfig` file:

```ini
[user]
    name = Your Name
    email = your.email@example.com

# -- Start coco config --
[coco]
    mode = interactive
    conventionalCommits = true
    defaultBranch = main
    verbose = false
    
    # Service configuration
    serviceProvider = openai
    serviceModel = gpt-4o
    serviceApiKey = sk-...
    serviceTokenLimit = 4096
    serviceTemperature = 0.3
# -- End coco config --
```

### Environment Variables

Set configuration options as environment variables. Coco reads `COCO_*` prefixed variables
and maps them to config fields:

```bash
# Core settings
export COCO_MODE=interactive
export COCO_VERBOSE=true
export COCO_CONVENTIONAL_COMMITS=true
export COCO_DEFAULT_BRANCH=main

# Service configuration
export COCO_SERVICE_PROVIDER=openai
export COCO_SERVICE_MODEL=gpt-4o
export COCO_SERVICE_API_KEY=sk-...          # or a provider-specific key (below)
export COCO_SERVICE_TOKEN_LIMIT=4096
export COCO_SERVICE_TEMPERATURE=0.3
export COCO_SERVICE_BASE_URL=https://openrouter.ai/api/v1  # OpenAI-compatible endpoints
export COCO_SERVICE_ENDPOINT=http://localhost:11434          # Ollama only

# Dynamic model routing
export COCO_SERVICE_DYNAMIC_MODEL_PREFERENCE=balanced
export COCO_SERVICE_DYNAMIC_MODELS='{"summarize":"gpt-4.1-nano","commit":"gpt-4.1-mini"}'

# Local usage stats (overrides the telemetry.usage config either way)
export COCO_USAGE_LOG=0          # force the local usage ledger off
# export COCO_USAGE_LOG=1        # force it on (or set a path to record there)

# File processing (comma-separated)
export COCO_IGNORED_FILES="*.lock,dist/*,node_modules/*"
export COCO_IGNORED_EXTENSIONS=".map,.min.js,.min.css"

# Provider-specific API keys (used as a fallback for the matching provider)
export OPENAI_API_KEY=sk-...                 # also OPEN_AI_KEY
export ANTHROPIC_API_KEY=sk-ant-...
export GEMINI_API_KEY=...                     # also GOOGLE_API_KEY
export MISTRAL_API_KEY=...
export AZURE_OPENAI_API_KEY=...
# Bedrock uses the AWS credential chain instead of an API key:
export AWS_ACCESS_KEY_ID=AKIA...
export AWS_SECRET_ACCESS_KEY=...
export AWS_REGION=us-east-1
```

Provider-specific API key environment variables are recognized and used as fallbacks when the
config does not include an explicit key. Each provider reads the matching variable(s):

| Provider | Environment variable(s) |
|----------|-------------------------|
| OpenAI | `OPENAI_API_KEY`, `OPEN_AI_KEY` |
| Anthropic | `ANTHROPIC_API_KEY` |
| Gemini | `GEMINI_API_KEY`, `GOOGLE_API_KEY` |
| Mistral | `MISTRAL_API_KEY` |
| Azure OpenAI | `AZURE_OPENAI_API_KEY` |
| Bedrock | AWS credential chain — `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_REGION` (no API key) |

## Variable Naming Conventions

When using different configuration methods, follow these naming conventions:

| Config File | Environment Variable | Git Config | CLI Flag |
|-------------|---------------------|------------|----------|
| `mode` | `COCO_MODE` | `coco.mode` | `--mode` |
| `conventionalCommits` | `COCO_CONVENTIONAL_COMMITS` | `coco.conventionalCommits` | `--conventional` |
| `includeBranchName` | `COCO_INCLUDE_BRANCH_NAME` | `coco.includeBranchName` | `--include-branch-name` |
| `service.provider` | `COCO_SERVICE_PROVIDER` | `coco.serviceProvider` | N/A |
| `service.model` | `COCO_SERVICE_MODEL` | `coco.serviceModel` | N/A |
| `service.apiKey` | `COCO_SERVICE_API_KEY` | `coco.serviceApiKey` | N/A |
| `service.baseURL` | `COCO_SERVICE_BASE_URL` | `coco.serviceBaseURL` | N/A |
| `service.endpoint` | `COCO_SERVICE_ENDPOINT` | `coco.serviceEndpoint` | N/A |
| `service.tokenLimit` | `COCO_SERVICE_TOKEN_LIMIT` | `coco.serviceTokenLimit` | N/A |
| `service.dynamicModelPreference` | `COCO_SERVICE_DYNAMIC_MODEL_PREFERENCE` | N/A | N/A |
| `service.dynamicModels` | `COCO_SERVICE_DYNAMIC_MODELS` (JSON) | N/A | N/A |

## Troubleshooting Configuration

### Quick Check

Run `coco doctor` to scan your configuration for common issues:

```bash
# Diagnose config problems
coco doctor

# Auto-fix what can be fixed (model upgrades, missing fields, etc.)
coco doctor --fix
```

### Common Issues

**1. API Key Not Found**
```bash
# Set via environment variable
export COCO_SERVICE_API_KEY=sk-...

# Or add to config file
{
  "service": {
    "authentication": {
      "type": "APIKey", 
      "credentials": {
        "apiKey": "sk-..."
      }
    }
  }
}
```

**2. pnpm Compatibility Issues**
```bash
# Update commitlint packages
pnpm add -D @commitlint/config-conventional@latest @commitlint/cli@latest

# Or disable commitlint validation
{
  "conventionalCommits": false
}
```

**3. Model Not Available**
```bash
# Check available models for your provider
coco init --scope project

# Or update to supported model
{
  "service": {
    "model": "gpt-4o"  // Use supported model
  }
}
```

### Validation

Use `coco init` to validate your configuration:

```bash
# Validate current configuration
coco init --scope project

# Test with verbose output
coco commit --verbose
```

## Best Practices

1. **Use Project-Specific Configs**: Keep `.coco.json` in your project root for team consistency
2. **Environment Variables for CI/CD**: Use environment variables in automated environments
3. **Git Config for Personal Settings**: Use `.gitconfig` for personal preferences across projects
4. **Secure API Keys**: Never commit API keys to version control; use environment variables or git config
5. **Start Simple**: Begin with basic configuration and add complexity as needed
6. **Run `coco doctor`**: After upgrading coco or changing config, run `coco doctor` to catch issues
7. **Regular Updates**: Keep your configuration updated with new features and model improvements

# Claude Code Plugins

## Installed

| Plugin | Source | What it does |
|---|---|---|
| `security-guidance` | anthropics-claude-code | Always-on hook: watches for XSS, injection, eval, dangerous HTML, and 6 other patterns on every edit |
| `frontend-design` | anthropics-claude-code | Production-grade UI guidance, anti-generic-AI-aesthetic rules |
| `code-review` | anthropics-claude-code | 5 parallel Sonnet agents reviewing PRs with confidence-based scoring |
| `typescript-lsp` | claude-plugins-official | Real-time TypeScript type errors and code navigation (requires `typescript-language-server` binary) |

## Marketplace added

- `anthropics/claude-code` — Anthropic's demo plugins repo (13+ plugins)
- Official marketplace (`claude-plugins-official`) — auto-available, no setup needed

## Install commands (reference)

```shell
/plugin marketplace add anthropics/claude-code
/plugin install security-guidance@anthropics-claude-code
/plugin install frontend-design@anthropics-claude-code
/plugin install code-review@anthropics-claude-code
/plugin install typescript-lsp@claude-plugins-official
/reload-plugins
```

## Plugins I skipped (and why)

| Plugin | Reason skipped |
|---|---|
| `commit-commands` | I own all git operations, not Claude |
| `pr-review-toolkit` | Overlaps with code-review, overkill for now |
| `explanatory-output-style` | I'm not a beginner, adds noise |
| `learning-output-style` | Same |
| `plugin-dev` | Later, when I want to build my own |
| `hookify` | Phase 4 of my setup plan |

## Available but not installed yet

| Plugin | When to install |
|---|---|
| `github@claude-plugins-official` | After Phase 1 setup (permissions + GitHub MCP) |
| `supabase@claude-plugins-official` | When Fitma dev starts |
| `sentry@claude-plugins-official` | When Fitma hits production |

## How to browse all available plugins

```shell
/plugin   # opens plugin manager UI
```
Then Tab to navigate: Discover → Installed → Marketplaces → Errors

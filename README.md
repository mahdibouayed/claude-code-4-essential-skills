# 4 Essential Skills for Claude Code

A beginner-friendly guide to four useful Claude Code capabilities from trusted projects. The copy-ready prompt guides you through environment checks, approval-based installation, privacy choices, and verification.

> **Start here:** [Open `install-prompt.md` and copy the full prompt](install-prompt.md).

## The four tools

| Tool | What it does | Official source |
| --- | --- | --- |
| **Find Skills** | Discovers agent skills; its `find-skills` capability helps Claude find and install useful skills. | [vercel-labs/skills](https://github.com/vercel-labs/skills) |
| **Skill Creator** | Creates, improves, and evaluates agent skills. | [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official) |
| **Superpowers** | Provides structured development workflows for brainstorming, planning, debugging, testing, and code review. | [obra/superpowers](https://github.com/obra/superpowers) |
| **Claude-Mem** | Keeps useful project context available across sessions. | [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) |

## Install

1. Open the [guided installation prompt](install-prompt.md) and copy it into Claude Code.
2. Review each proposed command and approve installations individually. Plugin commands are entered through Claude Code’s `/plugin` interface; the prompt explains how to proceed if Claude cannot access it.
3. Start a fresh Claude Code session after installation. Claude-Mem specifically requires a new session for its hooks and worker to initialize.

### Prerequisites

- Claude Code installed and working (Claude-Mem documents version **2.1.139 or later**).
- Node.js **22.20 or newer** and npm/npx for the Skills CLI. This also meets Claude-Mem’s documented Node.js minimum.
- Internet access to the four official sources and write access to your user-level Claude Code folders.

Official instructions cover Windows, macOS, and Linux. This repository has not independently tested installs on those operating systems; the prompt checks your environment and does not assume success.

## Privacy and scope

The prompt uses user-wide installs where supported, avoids overwriting configuration, and requires your approval before changes. Claude-Mem stores its local data under `~/.claude-mem` (equivalent user-home location on Windows). Cloud Sync is opt-in; anonymous usage analytics are enabled by default and can be disabled. Details are explained before setup.

## Troubleshooting

- **`npx` is missing or Node is too old:** update Node.js from its official distribution, reopen your terminal, and check `node --version` and `npm --version`.
- **A skill is not listed:** check `npx skills list --global --agent claude-code` and start a fresh session.
- **A plugin is not active:** check Claude Code’s `/plugin` Installed view, confirm User scope, and restart Claude Code.
- **Claude-Mem has no context yet:** its first marketplace session may prepare the launcher; start another fresh session. For persistent setup problems, use the official [Claude-Mem installation guide](https://github.com/thedotmack/claude-mem/blob/main/docs/public/installation.mdx).
- **The Skills CLI reports a symlink problem:** its documented `--copy` option is an alternative; the prompt asks before retrying with it.

## Official installation references

- [Skills CLI — Vercel Labs](https://github.com/vercel-labs/skills) · [CLI reference](https://github.com/vercel-labs/skills/blob/main/docs/commands.md) · [supported agents](https://github.com/vercel-labs/skills/blob/main/docs/agents.md)
- [Claude Plugins — Anthropic](https://github.com/anthropics/claude-plugins-official) · [Skill Creator](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/skill-creator)
- [Superpowers — official README and installation](https://github.com/obra/superpowers#installation)
- [Claude-Mem — official README](https://github.com/thedotmack/claude-mem) · [installation](https://github.com/thedotmack/claude-mem/blob/main/docs/public/installation.mdx) · [telemetry](https://github.com/thedotmack/claude-mem/blob/main/docs/public/telemetry.mdx)

---

Created by **Mahdi Bouayed**.

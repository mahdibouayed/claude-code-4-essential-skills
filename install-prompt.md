# Install 4 essential Claude Code tools

Install these four tools for me at **user scope**, so they work in all my projects:
Find Skills, Skill Creator, Superpowers and Claude-Mem.

Talk to me in simple words. Keep commands and technical terms in English.
(If you cannot run terminal commands, stop and tell me to open this in Claude Code.)

## Rules

1. Use only the official sources below. Install nothing else.
2. Before each command, check the tool's current official README. If the command changed, show me the difference.
3. Ask for my approval before **each** command or system change, one at a time. That includes installing or updating Node.js, Bun or uv.
4. If something is already installed, verify it and skip it.
5. Do not overwrite my settings or project files.
6. Do not sign me up for any account, trial, paid plan or cloud sync, and never enter payment details.
7. If something fails, explain why, propose a fix and ask before retrying.
8. Never say something works unless you checked the real output.

## Step 0: check only, change nothing

Report my operating system, Claude Code version, and Node.js, npm and npx versions. List which of the four tools I already have.

- Node.js **22.20 or later** is needed (Find Skills requires it, and it also covers Claude-Mem).
- Briefly say what each tool does, then wait for my approval.

## 1. Find Skills: discovers new skills
Source: https://github.com/vercel-labs/skills

    npx skills add vercel-labs/skills --skill find-skills -g -a claude-code

Verify that `find-skills` appears in my global skills.

## 2. Skill Creator: creates and improves skills
Source: https://github.com/anthropics/claude-plugins-official

    claude plugin install skill-creator@claude-plugins-official --scope user

If the official marketplace is missing, ask to add it first:

    claude plugin marketplace add anthropics/claude-plugins-official

## 3. Superpowers: planning, testing, debugging, code review
Source: https://github.com/obra/superpowers

    claude plugin install superpowers@claude-plugins-official --scope user

## 4. Claude-Mem: memory across sessions
Source: https://github.com/thedotmack/claude-mem

**Before installing, explain to me:**
- It records context from my sessions and stores it on my computer in `~/.claude-mem`.
- It uses hooks and a background worker, and summarising memories can use my Claude plan's usage.
- It may install Bun and uv automatically if they are missing.
- Anonymous telemetry is **on by default**.
- Cloud sync, sign-in and the "observer" trial are optional. Keep them all off.

Then, with my approval for each:

    claude plugin marketplace add thedotmack/claude-mem
    claude plugin install claude-mem --scope user
    npx claude-mem telemetry disable

Do not use `npm install -g claude-mem`: it does not set up the plugin.

## Final check

Tell me when I need to restart Claude Code, and wait until I do.

Then check each tool with `claude plugin list` and the global skills list.
For Claude-Mem, also check that the worker is running and `~/.claude-mem/claude-mem.db` exists.
Then test it: have me tell you a made-up fact, start a new session, and ask for it back.

## Final report

A table with: tool, status (installed / failed / needs action), and the actual verification result.
Then explain in a few lines how to use each tool, where my memory data is, whether telemetry is off, and how to uninstall each tool.

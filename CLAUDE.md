# Kestrel

AI trading desk for Solana meme coins: a Scout builds token snapshots, a code-only safety checklist gates them, a Claude trader decides buy or skip and plans the exit, a code-only Guardian protects open positions, and a nightly review retunes the rules inside hard bounds. **Paper mode first; live trading is behind an explicit switch.** Bun workspaces + Turborepo, TypeScript.

What it does and how it is configured is in [README.md](README.md). Read it when the task touches that area; do not copy it here.

## Layout

| Path | What it is |
| --- | --- |
| `apps/server` | Backend (scout, safety checklist, trader, guardian, nightly review, Telegram) |
| `apps/web` | Dashboard |
| `packages/shared` | Shared contracts |

## Commands

- `bun run check` before any push: typecheck, tests and build.
- `bunfig.toml` sets a seven-day release cooldown for new dependency versions. For a vetted urgent patch add `package@x.y.z` to `minimumReleaseAgeExcludes`; do not lower the cooldown. A trading bot that holds a wallet key makes a poisoned dependency a direct financial risk.

## Invariants (do not weaken)

- The ten safety rules' hard gates (mint and freeze authority, token extensions, liquidity, holder concentration, bundled supply, creator history, sell route, timing, portfolio limits) are enforced in code and can never be overridden by the AI.
- The Guardian protects positions with code only, no LLM. Nightly self-healing changes are validated against bounds and written as a new inspectable rule version.
- Live trading stays behind its explicit switch and off by default. Never enable it, never run a live trade, and never create or fund a wallet unless the user asks in that message.
- Wallet keys, RPC keys (Helius), the Anthropic key and the Telegram token never go in the repo, logs, tests or prompts; `.env` is local only.
- Every shipped change gets a `CHANGELOG.md` entry and a version bump (`/changelog` skill).

Global rules apply from `~/.claude/CLAUDE.md` and `~/.claude/rules/`. Observability is Watchdog.

---
type: project
title: Claude Jeopardy
created: 2026-06-07
updated: 2026-06-11
tags: [game, live-stream, education, claude-code]
related: ["[[content-machine]]"]
---

# Claude Jeopardy

Game-show-style quiz that teaches Claude Code slash commands, keyboard shortcuts, basics, hooks, MCP, subagents, plan mode, the Anthropic API, prompt caching, and more. Built for live streams + audience play.

## Launch

Double-click `claude-jeopardy.html` — runs entirely in the browser, no server, no install. Works offline (only external dep is canvas-confetti from CDN).

Or from the terminal:

```bash
open "claude-jeopardy.html"
```

On macOS, there's also a `Claude Jeopardy.command` shortcut on the Desktop (when installed) that launches the game with a double-click.

## Rounds

Four rounds, pick which one to play at the start screen:

1. **Round 1: Foundations** — Slash Commands · Keyboard Shortcuts · Claude Code Basics · Pro Features
2. **Round 2: Power User** — Hooks & Events · MCP Servers · Subagents · Settings & Config
3. **Round 3: Ship Mode** — Git & Worktrees · Plan Mode · Debug & Doctor · Tools & Permissions
4. **Round 4: AI Power Stack** — Claude API · Models & Pricing · Prompt Caching · Agentic Patterns

After finishing a round, click "Next Round →" on the end screen to roll straight into the next one (scores reset between rounds).

## Features

- **Board** — 4 categories × 3 difficulties ($100/$300/$500), 156+ questions across the rounds (random pick per cell each game so replays vary)
- **Daily Double** — one random tile per game; click to wager any amount
- **Final Jeopardy** — triggers after all 12 tiles cleared; wager + final question
- **Streak combo** — 2 in a row = STREAK!, 3 = ON FIRE! (x2), 4+ = UNSTOPPABLE! (x3 multiplier on next correct answer)
- **Audience Poll** — type in chat's votes, reveal animated bar chart
- **Review Misses** — post-game card deck of every question you got wrong + the WHY
- **2-player mode** — pass-and-play (toggle at start screen, defaults to 1P)
- **Sound effects** — synthesized via Web Audio API, no files
- **Screen flash** — green/red feedback so it pops on stream

## Keyboard shortcuts (during a question)

- `1` `2` `3` `4` → pick answer A/B/C/D
- `Space` or `Enter` → advance after answer revealed
- `P` → open the Audience Poll panel
- `Enter` → confirm a wager (Daily Double / Final Jeopardy)

## Adding more questions

Edit `claude-jeopardy.html`. Round 1 lives in `let questions = { ... }`. Rounds 2-4 live inside `const ROUND_BANKS = [...]`. Each tile is an array — add a new object to expand the pool. Same shape for `finalJeopardyPool`.

```js
{
  q: "Your question here.",
  choices: ["A choice", "B choice", "C choice", "D choice"],
  answer: 2,  // 0-indexed
  why: "The teaching explanation that shows after the answer is revealed."
}
```

## Status

Built 2026-06-07 for live-stream demos. Expanded 2026-06-11 to four rounds (Foundations, Power User, Ship Mode, AI Power Stack) and added a `Claude Jeopardy.command` Desktop launcher. Solo mode tuned for streaming; 2-player mode preserved for offline game night.

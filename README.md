# Amazon Book Agent

A Claude Code slash command that finds a book on Amazon.in, confirms the details with you, adds it to cart, and hands off at checkout — all via natural language.

## Demo

```
/buy Atomic Habits by James Clear
/buy The Lean Startup
/buy beyond belief by nir eyal
```

Claude navigates Amazon, finds the right edition, confirms price and availability, adds to cart, and stops before payment.

## How it works

One file: `.claude/commands/buy.md`

It's a Claude Code [slash command](https://docs.anthropic.com/en/docs/claude-code/slash-commands) that instructs Claude to use the [Playwright MCP](https://github.com/microsoft/playwright-mcp) for browser automation. No code, no dependencies — just a prompt with structured steps.

The command:
1. Searches Amazon.in for the title/author
2. Identifies the best match (prefers Paperback/Hardcover over Kindle)
3. Shows you the book details and asks for confirmation
4. Adds to cart and navigates to checkout
5. Stops — you take over for payment

## Setup

**Prerequisites:**
- [Claude Code](https://claude.ai/code) (March 2026+)
- Playwright MCP configured in your Claude Code settings

**Install Playwright MCP** (if not already):
```bash
claude mcp add playwright npx @playwright/mcp --browser firefox
```

**Clone and use:**
```bash
git clone https://github.com/YOUR_USERNAME/amazon-book-agent
cd amazon-book-agent
claude  # opens Claude Code in this directory
```

Then just run `/buy [book title]`.

## Project structure

```
.claude/
  commands/
    buy.md        # the slash command
  settings.json   # auto-allows Playwright MCP tool calls
```

## Notes

- Targets Amazon.in — tweak the URL in `buy.md` for other regions
- Requires an Amazon account logged in via the browser
- Claude stops before any payment — it never sees or handles card details

## Why this exists

In March 2026, Claude Code supports slash commands as plain markdown files. Pair that with Playwright MCP and you get a fully functional shopping agent in ~100 lines of prompt. No Python, no APIs, no infrastructure.

It's a useful demo of what agentic Claude Code looks like in practice.

# Monime integration skill for Claude Code

A production playbook for integrating [Monime](https://monime.io) — Sierra Leone payments (mobile money, card, bank) — distributed as a [Claude Code](https://claude.com/claude-code) skill so AI coding agents can apply it automatically when a developer asks "integrate Monime payments."

## What is this

Claude Code skills are markdown files with frontmatter that Claude loads on-demand when their `description` matches what a developer is working on. This skill packages everything needed to do a clean Monime integration:

- Auth + smoke-test recipe
- Hosted Checkout Session creation
- Webhook HMAC-SHA256 verification (with the underscore-separator detail correctly handled)
- Event taxonomy and intent matching
- Reference TypeScript verifier
- Webhook handler skeleton (Next.js App Router)
- Common gotchas around domain routing, server-action redirects, and tokens
- DB schema sketch
- Integration checklist

It's distilled from a real production integration and covers the non-obvious details that aren't immediately apparent from the API responses.

## Install

```bash
git clone https://github.com/Hadesalive/monime-claude-skill.git \
  ~/.claude/skills/monime-integration
```

That's it. The skill is now globally available across all your Claude Code sessions and projects.

### Update later

```bash
cd ~/.claude/skills/monime-integration && git pull
```

### Verify

In any Claude Code session, ask:
> "Show me what skills are available"

You should see `monime-integration` in the list with its description.

## How Claude uses it

When you ask Claude something like:

- "Wire up Monime payments for this Next.js app"
- "My Monime webhook keeps returning 401"
- "How do I verify the Monime signature"
- "Add a donation form that takes mobile money"

Claude matches against the skill's `description`, loads `SKILL.md`, and applies the patterns inside — auth setup, verifier code, handler structure, event handling, etc.

## Structure

```
monime-claude-skill/
├── SKILL.md         ← the playbook itself (markdown with YAML frontmatter)
├── README.md        ← this file
└── LICENSE          ← MIT
```

## Compatibility

- Claude Code 1.0+
- Anthropic Claude Code SDK
- Node.js examples target 18+ (uses native `node:crypto`)
- Framework examples target Next.js App Router but adapt cleanly to Express, Fastify, Hono, etc.

## Contributing

Open an issue or PR if:
- An API response shape has drifted from what the playbook says
- A new event name fires that isn't in the taxonomy
- A new gotcha bites you that's worth documenting
- The webhook signing scheme changes in a new API release

Keep edits focused — this is meant to be read in 10 minutes by a developer (or in milliseconds by an LLM).

## License

MIT — see `LICENSE`.

## Not affiliated

This is a community-maintained skill. For official Monime documentation see [docs.monime.io](https://docs.monime.io). For Monime support contact [dev@monime.io](mailto:dev@monime.io).

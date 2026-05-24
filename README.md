# Monime integration playbook for AI coding tools

A production playbook for integrating [Monime](https://monime.io) — Sierra Leone payments (mobile money, card, bank) — packaged for every major AI coding assistant so the same battle-tested knowledge applies whether you use Claude Code, Cursor, Windsurf, Copilot, Aider, or Google Antigravity.

The repo ships **one canonical playbook** (in `SKILL.md`) and per-tool wrappers under `dist/` so each tool loads it via its native config format.

## What's inside the playbook

- Auth setup + smoke-test recipe
- Hosted Checkout Session creation
- HMAC-SHA256 webhook verification (with the underscore-separator gotcha correctly handled)
- Event taxonomy and intent matching strategies
- Reference TypeScript verifier
- Webhook handler skeleton (Next.js App Router; adapts to Express/Hono/Fastify)
- Domain routing + Next.js Server Action redirect gotchas
- DB schema sketch
- Integration checklist

All distilled from a real production integration covering the non-obvious details that aren't apparent from API responses.

---

## Install per tool

Pick your platform. All variants contain the same playbook content — only the wrapper differs.

### 🟣 Claude Code (user-level — works across all projects)

```bash
git clone https://github.com/Hadesalive/monime-claude-skill.git \
  ~/.claude/skills/monime-integration
```

### 🔵 Cursor

**Project-level (recommended, new MDC format):**
```bash
mkdir -p .cursor/rules
curl -fsSL https://raw.githubusercontent.com/Hadesalive/monime-claude-skill/main/dist/cursor/.cursor/rules/monime-integration.mdc \
  -o .cursor/rules/monime-integration.mdc
```

**Project-level (legacy `.cursorrules`):**
```bash
curl -fsSL https://raw.githubusercontent.com/Hadesalive/monime-claude-skill/main/dist/cursor/.cursorrules \
  -o .cursorrules
```

### 🟢 Windsurf

```bash
curl -fsSL https://raw.githubusercontent.com/Hadesalive/monime-claude-skill/main/dist/windsurf/.windsurfrules \
  -o .windsurfrules
```

For user-global rules instead, copy the contents into `~/.codeium/windsurf/memories/global_rules.md`.

### ⚫ GitHub Copilot

```bash
mkdir -p .github
curl -fsSL https://raw.githubusercontent.com/Hadesalive/monime-claude-skill/main/dist/copilot/.github/copilot-instructions.md \
  -o .github/copilot-instructions.md
```

### 🟡 Aider

```bash
curl -fsSL https://raw.githubusercontent.com/Hadesalive/monime-claude-skill/main/dist/aider/CONVENTIONS.md \
  -o CONVENTIONS.md
# Then load it on every session:
aider --read CONVENTIONS.md
```

### 🔴 Google Antigravity

```bash
mkdir -p .agent/rules
curl -fsSL https://raw.githubusercontent.com/Hadesalive/monime-claude-skill/main/dist/antigravity/.agent/rules/monime-integration.md \
  -o .agent/rules/monime-integration.md
```

### ⚪ Any other tool (Continue, Cline, Zed, custom agents, etc.)

The generic markdown lives at `dist/generic/monime-integration.md` — paste it into whatever context-loading mechanism your tool offers.

```bash
curl -fsSL https://raw.githubusercontent.com/Hadesalive/monime-claude-skill/main/dist/generic/monime-integration.md
```

---

## How AI tools use it

When a developer asks something like:

- "Wire up Monime payments for this Next.js app"
- "My Monime webhook keeps returning 401"
- "How do I verify the Monime signature"
- "Add a donation form that takes mobile money"

The AI matches against the playbook's description/triggers, loads the content, and applies the patterns inside — auth setup, verifier code, handler structure, event handling, etc.

---

## Repo structure

```
monime-claude-skill/
├── SKILL.md                                          ← canonical playbook (Claude Code format)
├── README.md                                         ← this file
├── LICENSE                                           ← MIT
└── dist/                                             ← platform-specific wrappers
    ├── cursor/
    │   ├── .cursor/rules/monime-integration.mdc     ← new MDC format
    │   └── .cursorrules                              ← legacy
    ├── windsurf/.windsurfrules
    ├── copilot/.github/copilot-instructions.md
    ├── aider/CONVENTIONS.md
    ├── antigravity/.agent/rules/monime-integration.md
    └── generic/monime-integration.md                 ← plain markdown for any tool
```

---

## Compatibility

- **Languages**: Node.js 18+ (uses native `node:crypto`); patterns adapt to Python, Go, etc.
- **Frameworks**: Examples use Next.js App Router but logic is framework-agnostic.
- **Monime API**: pinned to `caph.2025-08-23`.

---

## Contributing

PRs welcome if:
- An API response shape has drifted from what the playbook says
- A new event name fires that isn't in the taxonomy
- A new gotcha bites you that's worth documenting
- The webhook signing scheme changes in a new API release
- A new AI coding tool needs a wrapper added under `dist/`

Edit `SKILL.md` (the canonical source). Regenerate platform variants:

```bash
# Strip frontmatter to get the body
awk '/^---$/{c++; next} c>=2' SKILL.md > /tmp/body.md
# Rebuild each dist file from that body + its platform header
# (see commit history for examples)
```

Keep edits focused — the playbook is meant to be read in 10 minutes by a developer (or in milliseconds by an LLM).

---

## License

MIT — see [`LICENSE`](./LICENSE).

## Not affiliated

This is a community-maintained playbook. For official Monime documentation see [docs.monime.io](https://docs.monime.io). For Monime support contact [dev@monime.io](mailto:dev@monime.io).

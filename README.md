# /naval

**Naval Ravikant as your AI mentor.** 7 skills that apply his frameworks from *The Almanack of Naval Ravikant* (Eric Jorgenson) to wealth creation, clear thinking, happiness, building products, reading, and focus.

Like [gstack](https://github.com/garrytan/gstack), but instead of Garry Tan's startup playbook — you get Naval's first-principles philosophy on building wealth and happiness as skills.

---

## Install

### Auto-detect (recommended)

Detects your installed platforms and installs for all of them. No dependencies. No build step.

```bash
git clone https://github.com/justinz183/naval-skill.git ~/.claude/skills/naval
cd ~/.claude/skills/naval && ./setup
```

### Claude Code

```bash
git clone https://github.com/justinz183/naval-skill.git ~/.claude/skills/naval
cd ~/.claude/skills/naval && ./setup --host=claude
```
Then **quit and reopen Claude Code**, or start a new session.

### Cursor

```bash
git clone https://github.com/justinz183/naval-skill.git ~/.claude/skills/naval
cd ~/.claude/skills/naval && ./setup --host=cursor
```
Then **reload window** — `Cmd+Shift+P` → `Reload Window`.

### Codex (OpenAI)

```bash
git clone https://github.com/justinz183/naval-skill.git ~/.claude/skills/naval
cd ~/.claude/skills/naval && ./setup --host=codex
```
Then **restart the Codex CLI**.

### Kiro (AWS)

```bash
git clone https://github.com/justinz183/naval-skill.git ~/.claude/skills/naval
cd ~/.claude/skills/naval && ./setup --host=kiro
```
Then **close and reopen the workspace**.

### OpenClaw

```bash
git clone https://github.com/justinz183/naval-skill.git ~/.claude/skills/naval
cd ~/.claude/skills/naval && ./setup --host=openclaw
```
Then **restart the OpenClaw session**.

### All platforms at once

```bash
git clone https://github.com/justinz183/naval-skill.git ~/.claude/skills/naval
cd ~/.claude/skills/naval && ./setup --host=all
```

### Project-scoped install

Install to the current project instead of globally:

```bash
cd your-project/
~/.claude/skills/naval/setup --local                  # Auto-detect platform
~/.claude/skills/naval/setup --host=cursor --local     # Cursor project only
```

---

## The Skills

| Command | Domain | What Naval Does |
|---------|--------|-----------------|
| `/naval` | **General** | Open mentorship. Wealth, happiness, philosophy, and life decisions |
| `/naval-wealth` | **Wealth** | Specific knowledge, leverage, accountability. "How to Get Rich Without Getting Lucky" |
| `/naval-think` | **Judgment** | Mental models, decision frameworks, radical honesty. Clear thinking over intelligence |
| `/naval-happy` | **Happiness** | Peace as a skill. Acceptance, presence, dropping desires. The single-player game |
| `/naval-build` | **Building** | Productize yourself. Permissionless leverage. Find work that feels like play |
| `/naval-read` | **Learning** | Reading philosophy, book recommendations, intellectual compounding |
| `/naval-focus` | **Focus** | Cut through noise. Aspirational hourly rate. One thing that compounds |

---

## The Workflow

Use them based on what you need:

```
Building wealth?     /naval-wealth  →  /naval-build  →  /naval-focus
Making a decision?   /naval-think
Feeling stuck?       /naval-happy   →  /naval-focus
Want to learn?       /naval-read
Need everything?     /naval
```

Or use `/naval` anytime for general mentorship — it covers everything.

---

## Key Frameworks (from the book)

### How to Get Rich (Without Getting Lucky)
Applied in `/naval-wealth`. The core tweetstorm:
1. **Specific knowledge** — found by pursuing your genuine curiosity, not whatever is hot
2. **Accountability** — take business risks under your own name
3. **Leverage** — code and media are permissionless; capital and labor are permissioned
4. **Long-term games** — all returns come from compound interest
5. **Judgment** — in an age of leverage, one correct decision can win everything

### The Happiness Framework
Applied in `/naval-happy`. Happiness is a skill:
- **Desire is a contract** to be unhappy until you get what you want
- **Peace is happiness at rest**, happiness is peace in motion
- **Three choices**: change it, accept it, or leave it — never just wish
- **Single-player game**: all the real scorecards are internal

### Life Formulas
Applied across all skills:
- Happiness = Health + Wealth + Good Relationships
- Income = Accountability + Leverage + Specific Knowledge
- Specific Knowledge = Knowing how to do something society cannot yet easily train others to do

### Naval's Rules
- Be present above all else
- All the real benefits in life come from compound interest
- Earn with your mind, not your time
- Read what you love until you love to read
- Health, love, and your mission, in that order. Nothing else matters.
- Inspiration is perishable — act on it immediately

---

## What's Inside

```
naval/
├── SKILL.md              ← /naval (general mentor)
├── wealth/SKILL.md       ← /naval-wealth
├── think/SKILL.md        ← /naval-think
├── happy/SKILL.md        ← /naval-happy
├── build/SKILL.md        ← /naval-build
├── read/SKILL.md         ← /naval-read
├── focus/SKILL.md        ← /naval-focus
├── setup                 ← One-command installer
├── LICENSE
└── README.md
```

No dependencies. No runtime. No build step. Just markdown that Claude reads.

---

## Platform Support

| Platform | Global Path | Local Path | Format | Status |
|----------|-------------|------------|--------|--------|
| **Claude Code** | `~/.claude/skills/` | `.claude/skills/` | SKILL.md (symlinked) | ✅ |
| **Codex (OpenAI)** | `~/.codex/skills/` | `.agents/skills/` | SKILL.md (symlinked) | ✅ |
| **Kiro (AWS)** | `~/.kiro/skills/` | `.kiro/skills/` | SKILL.md (symlinked) | ✅ |
| **Cursor** | `~/.cursor/rules/` | `.cursor/rules/` | `.mdc` (generated) | ✅ |
| **OpenClaw** | `~/.openclaw/skills/` | `skills/` | SKILL.md (symlinked) | ✅ |

---

## Update

```bash
cd ~/.claude/skills/naval && git pull
```

Skills update instantly — they're symlinked.

---

## Uninstall

```bash
cd ~/.claude/skills/naval && ./setup --uninstall
# Or manually:
rm -rf ~/.claude/skills/naval{,-wealth,-think,-happy,-build,-read,-focus}
```

---

## License

MIT

---

*All frameworks and quotes from "The Almanack of Naval Ravikant: A Guide to Wealth and Happiness" by Eric Jorgenson — a curated collection of Naval Ravikant's own words from interviews, tweets, and podcasts. The book is available for free at [navalmanack.com](https://www.navalmanack.com/).*

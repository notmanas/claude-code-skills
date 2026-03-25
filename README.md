# Claude Code Skills

**I don't know what I don't know. So I built skills that do.**

---

## Why this exists

I'm an engineer building a product solo. I can write code all day — but that's maybe 30% of what shipping a product actually takes. UX design, product strategy, data validation, bug triage methodology, roadmap prioritization — I don't have a team of specialists for any of it. When my dashboard feels off, I can't articulate why. When I'm deciding what to build next, I'm guessing instead of reasoning. When data doesn't match, I don't have a systematic way to trace it.

I tried asking Claude for help. "Consider improving the visual hierarchy." "The layout could benefit from better spacing." Cool. That's like a code reviewer saying "consider making the code better." No principles cited. No reasoning. No methodology. Just vibes.

The problem isn't that Claude is dumb. The problem is that I'm asking it to be an expert without giving it expertise.

So I started building skills differently. Instead of "be a UX expert," I gave Claude actual knowledge bases — audit frameworks, design principles, decision guides, triage methodology. The kind of stuff a specialist carries in their head after years of doing the work. Now when it tells me something is wrong, it tells me *why* it's wrong and what the fix looks like. When it helps me prioritize, it's reasoning from frameworks, not improvising. I don't just get a review — I learn something every time I run it.

That's the whole idea behind these skills: **I don't know what I don't know, so I built tools that do.** Every skill is backed by real methodology. Every finding cites its reasoning. Every recommendation is grounded in something I can look up, verify, and learn from.

Not vibes. Not "consider improving X." Real information that makes me less ignorant every time I use it.

---

## Install

Each skill is a self-contained folder. Grab what you need.

```bash
# Option 1: degit (no clone, no git history, just the skill)
npx degit notmanas/claude-code-skills/skills/ux-expert .claude/skills/ux-expert

# Option 2: clone and copy
git clone https://github.com/notmanas/claude-code-skills.git
cp -r claude-code-skills/skills/ux-expert your-project/.claude/skills/ux-expert
```

No config. No dependencies. Just markdown files that Claude Code picks up automatically.

---

## Available Skills

| Skill | What it does | Knowledge base |
|-------|-------------|----------------|
| **[ux-expert](skills/ux-expert/)** | Audits pages across 8 UX dimensions. Explains the principle behind every finding. Proposes redesigns with wireframes and implementation-ready specs. | ~2,000 lines |

More coming.

---

## What makes these different

**They teach you while they work.** Every finding comes with the principle behind it — not just "this is wrong" but "this is wrong because of Shneiderman's Mantra, which says X, and here's what that means for your page." You're not just getting a review. You're building intuition you didn't have before.

**They're backed by real knowledge.** Each skill ships with reference files — curated methodology, not prompt engineering. The UX skill carries Gestalt principles, cognitive load theory, component library guides, and anti-pattern catalogs. About 2,000 lines of domain knowledge that Claude loads on demand.

**They read your actual code.** The real components, state management, and layout logic. Findings reference specific files and line numbers. For visual audits like UX, attach a screenshot for even better results — if you use Anthropic's Chrome MCP extension, it can capture them automatically.

**They produce specs, not suggestions.** The output is something you can build from — wireframes, component choices, data requirements, interaction behavior.

---

## What the output looks like

`/ux-expert audit the analytics page`:

```
Finding: Primary KPI Not on Dashboard
Severity: Critical
Dimension: Information Architecture

Problem:
  The user's most important metric requires leaving the Dashboard.
  That's 3-4 interactions for the #1 thing they check every morning.

Principle:
  Shneiderman's Mantra — overview first, zoom and filter, details on
  demand. The overview must contain the primary metric.

Fix:
  Add a compact summary row with color-coded status indicators.
  Click-through navigates to the detail view.
```

Not "consider improving the information architecture." The problem, the principle, and what to build.

---

## How skills work

```
your-project/
└── .claude/skills/
    └── ux-expert/
        ├── SKILL.md                  # persona + process + principles
        └── references/
            ├── ux-principles.md      # visual hierarchy, cognitive load, Gestalt
            ├── audit-methodology.md  # 8-dimension audit framework
            └── component-libraries.md # antd, shadcn, Recharts, Tremor
```

`SKILL.md` defines who Claude becomes and how it works. Reference files are the knowledge base — loaded on demand so they don't eat your context window. Each skill is self-contained. No shared dependencies between skills.

Usage:
```
/ux-expert audit the settings page
/ux-expert redesign the dashboard for mobile
/ux-expert help me choose chart components for time-series data
```

---

## Who this is for

Solo devs and small teams who are building with Claude Code and need expertise they don't have — not generic AI advice, but grounded methodology that helps you make better decisions and understand why.

---

## Contributing

Got a skill backed by real methodology? Not a prompt wrapper — something with actual domain knowledge behind it, tested on a real project.

PR it. Structure: `skills/your-skill/SKILL.md` + `skills/your-skill/references/`. Self-contained. No shared deps.

---

## License

[MIT](LICENSE)

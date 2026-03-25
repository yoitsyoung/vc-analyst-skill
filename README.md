# VC Analyst — Claude Code Skill

Institutional-grade venture capital due diligence powered by a **multi-agent architecture** for [Claude Code](https://docs.anthropic.com/en/docs/claude-code).

The main agent acts as a thin orchestrator (managing partner) while specialized sub-agents perform deep research in isolated context windows (junior analysts), returning structured JSON summaries that get synthesized into comprehensive investment memos.

## What It Does

Given one or more project/company names, this skill will:

1. **Parse inputs** and detect each project's stage (Idea → Mature)
2. **Dispatch parallel sub-agents** for each project across 7 dimensions:
   - Product Scout — product, roadmap, UX, docs, revenue model
   - Competitive Intel — moats, competitors, differentiation
   - Traction Analyzer — social metrics, on-chain data, revenue
   - Tech Deep Dive — GitHub, code quality, security, architecture
   - Background Scout — founder education, career, credentials
   - Social Influence Scanner — Twitter, LinkedIn, thought leadership
   - Track Record & Wealth Analyzer — past exits, funding, financial signals
3. **Cross-compare** projects (if batch analysis)
4. **Synthesize** structured investment memos with scorecards and recommendations

## Architecture

```
Main Agent (Managing Partner / Orchestrator)
│
├─ Phase 1: Input Parsing & Stage Detection
│
├─ Phase 2: Per-Project Dispatch (parallel)
│   ├─ Product Scout ────────┐
│   ├─ Competitive Intel ────┤
│   ├─ Traction Analyzer ────┤ PROJECT
│   ├─ Tech Deep Dive ───────┘
│   ├─ Background Scout ─────┐
│   ├─ Social Influence ─────┤ FOUNDER
│   └─ Track Record/Wealth ──┘
│
├─ Phase 3: Cross-Project Comparison
│
└─ Phase 4: Investment Memo Synthesis
```

## Key Features

- **Zero Hallucination Policy** — Every claim is tagged as Confirmed, Estimated, or Not Found with source URLs. Absence of data is explicitly reported.
- **Stage-Calibrated Scoring** — A pre-product project isn't penalized for having no traction; a growth-stage project IS penalized for having no GitHub.
- **Multi-Search Strategy** — Each sub-agent fires WebSearch, Exa, and web fetches in parallel for maximum coverage.
- **Context Isolation** — Sub-agents work in fresh context windows so one blocked URL doesn't pollute the whole analysis.
- **Batch Analysis** — Analyze multiple projects in parallel with cross-project comparison matrices.

## Installation

### Option 1: Install via Claude Code CLI
```bash
claude install-skill https://github.com/YOUR_USERNAME/vc-analyst-skill
```

### Option 2: Manual Installation
Copy the files into your Claude Code skills directory:
```bash
mkdir -p ~/.claude/skills/vc-analyst/prompts
cp SKILL.md ~/.claude/skills/vc-analyst/
cp prompts/*.md ~/.claude/skills/vc-analyst/prompts/
```

## Usage

Invoke the skill with any of these trigger phrases:

```
/vc-analyst Analyze [project name]
/vc-analyst Do DD on [project URL]
/vc-analyst Investment memo for [company]
/vc-analyst Compare [Project A] vs [Project B] vs [Project C]
```

Or just describe what you want naturally:
- "Analyze this startup for investment potential"
- "Do due diligence on these 5 projects"
- "Should I invest in [project]?"
- "Evaluate these founders"

## Example Output

The skill produces structured investment memos with:

```
═══════════════════════════════════════════════════════
INVESTMENT MEMO: [Project Name]
═══════════════════════════════════════════════════════

▸ VERDICT: [INVEST / MONITOR / PASS]
▸ CONVICTION: [1-10]
▸ STAGE: [Idea / Building / Launched / Growth / Mature]
▸ DATA QUALITY: [Rich / Moderate / Sparse]

1. Executive Summary
2. Product & Strategy
3. Competitive Landscape
4. Traction & Metrics
5. Technology
6. Founder & Team
7. Risks & Concerns
8. Bull Case / Bear Case
9. Scorecard (stage-calibrated, 7 dimensions)
10. Recommendation & Next Steps
```

## File Structure

```
vc-analyst-skill/
├── SKILL.md                          # Main orchestrator prompt
├── README.md                         # This file
└── prompts/
    ├── product-scout.md              # Product analysis sub-agent
    ├── competitive-intel.md          # Competitive landscape sub-agent
    ├── traction-analyzer.md          # Metrics & traction sub-agent
    ├── tech-deep-dive.md             # Technical assessment sub-agent
    ├── background-scout.md           # Founder background sub-agent
    ├── social-influence.md           # Social influence sub-agent
    └── track-record-wealth.md        # Track record & wealth sub-agent
```

## Requirements

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) CLI
- Web search tools (WebSearch, Exa) for research capabilities
- WebFetch for crawling project websites

## Covers

- Crypto / Web3 projects (DeFi, NFTs, L1/L2, DAOs, tokens)
- Traditional tech startups (SaaS, AI, fintech, consumer)
- Single project deep dives or batch analysis (tested up to 8 projects)

## Ethical Notes

- Wealth assessment uses only publicly observable signals
- Age estimation framed as "career stage," not specific age
- Social media analysis limited to public profiles
- Pseudonymous founders are respected — no doxxing attempts
- The "propensity to grind" heuristic is pattern-based, always caveated

## License

MIT

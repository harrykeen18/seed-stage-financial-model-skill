# Seed-Stage Financial Model Builder

A Claude Desktop skill that builds investor-ready, seed-stage financial models in Excel for UK tech startups.

## What it does

Give Claude your startup's details and it builds a complete 24-month financial model with:

- **9-sheet Excel workbook** — Assumptions, Dashboard, Revenue, Headcount, OpEx, Infrastructure, P&L, Cash Flow, Scenarios
- **6 company types** — SaaS, Marketplace, Hardware, Deep-Tech/AI, Services, Fintech (or hybrids)
- **Type-specific revenue formulas** — MRR with churn, usage-based, GMV x take rate, licensing, services utilization, unit sales
- **4 scenario analysis** — Base, Bull, Bear, Conservative with 6 toggle parameters
- **Series A readiness scorecard** — ARR, NRR, CAC Payback, Burn Multiple, and more
- **UK tax regime** — Corporation Tax, VAT, R&D Tax Credits, SEIS/EIS eligibility tracking, Patent Box, Apprenticeship Levy, EMI share options

## Install

### Claude Desktop

1. Download `fin-model-skill.zip` from the [latest release](../../releases/latest)
2. Open Claude Desktop → Settings → Features → Custom Skills
3. Upload the zip file

### Claude Code

Add to your project's `CLAUDE.md`:

```
See claude-fin-model-skill.md for financial model building instructions.
```

Or copy `claude-fin-model-skill.md` into your project directory.

## Usage

Start a conversation with Claude and describe your startup:

> "Build a financial model for a UK SaaS startup called Acme Analytics. We have £2M seed funding, 3 co-founders, and plan to launch our first product at month 4."

Claude will ask you structured questions about your company type, funding, team, revenue model, costs, and tax situation — then build the model sheet by sheet, checking in at each stage.

### Example prompts by company type

| Type | Example prompt |
|---|---|
| **SaaS** | "Build a model for a B2B SaaS with £3M seed, MRR starting at £5k" |
| **Marketplace** | "Model a UK marketplace connecting freelancers with SMEs, £1.5M pre-seed" |
| **Hardware** | "Financial model for an IoT sensor startup, £5M seed, first units ship at M8" |
| **Deep-Tech/AI** | "Build a model for an AI company with £30M seed and heavy compute costs" |
| **Services** | "Model a consulting startup with 5 practitioners, £500k seed" |
| **Fintech** | "Build a model for a payments startup needing FCA approval at M6" |

## What's in the model

### Sheets

1. **Assumptions** — Single source of truth for all inputs (blue text = editable)
2. **Dashboard** — KPI cards and chart-ready data tables
3. **Revenue** — Bottom-up build per stream with inflection events and unit economics
4. **Headcount** — Hiring waves, payroll, NICs, Apprenticeship Levy, EMI
5. **OpEx** — Non-payroll operating expenses
6. **Infrastructure** — R&D and production infrastructure (conditional)
7. **P&L** — Full profit & loss with type-specific COGS and Patent Box
8. **Cash Flow** — Cash movements, R&D credits, VAT, SEIS/EIS tracker
9. **Scenarios** — 4 scenarios + Series A readiness scorecard

### UK-specific features

- Employer's NICs with secondary threshold
- VAT quarterly payments
- R&D Tax Credits (SME scheme)
- SEIS/EIS eligibility tracking with threshold monitoring
- Patent Box (10% rate on qualifying profits)
- Apprenticeship Levy (>£3M payroll)
- EMI share option scheme accounting

## Files

```
├── README.md
├── claude-fin-model-skill.md    # Full skill source (for Claude Code)
└── fin-model-skill/
    └── SKILL.md                 # Packaged for Claude Desktop (with YAML frontmatter)
```

## License

MIT

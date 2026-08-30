# Legacy-STR-AI

**AI-powered acquisition and underwriting system for exceptional vacation properties that are simultaneously great investments, great family assets, and long-term legacy holdings.**

> Status: **Mission & planning phase.** No application code exists yet — this repository currently defines the concept, strategy, and roadmap so that future development (human or AI-agent-driven) starts with full context.

---

## Mission

Identify desirable vacation markets where our family would genuinely want to own property, then use AI to search those markets for **unusually attractive or underpriced acquisition opportunities** — with special emphasis on deals where **seller financing, creative financing, or unusually favorable purchase terms** may be available.

The objective is **not** simply to maximize Airbnb yield. We are looking for properties at the intersection of:

```
   Great Investment
        ×
Great Vacation Market
        ×
Favorable Acquisition Terms
        ×
    STR Income
        ×
Potential Tax Advantages
        ×
   Family Utility
        ×
Long-Term Legacy Ownership
```

These are properties we could own for **decades**: use personally with our family, generate short-term rental income when we're not using them, benefit from appreciation and tax efficiency along the way, and eventually pass down as family assets.

## Underwriting Dimensions

The system will eventually evaluate every candidate property across all of these dimensions **simultaneously**:

**Acquisition**
- Purchase price versus intrinsic/market value
- Seller motivation signals
- Seller-financing / creative-financing potential

**Short-Term Rental Economics**
- STR legality and permitting in the specific jurisdiction
- Airbnb/VRBO revenue potential
- Occupancy and ADR (average daily rate)
- Seasonality profile
- Operating expenses
- Net cash flow

**Long-Term Value**
- Appreciation potential
- Tax considerations
- Cost-segregation / depreciation potential where applicable
- Personal/family desirability
- Long-term legacy value

A property must clear the bar across the full intersection — a spectacular STR yield in a market we'd never visit fails, and a dream vacation home with hopeless economics fails too.

## Tax Treatment Policy

Tax outcomes (depreciation, cost segregation, STR loss treatment, etc.) are **always modeled as scenario analysis** — ranges and possibilities, never guarantees — and **flagged for review by qualified tax professionals** before being relied upon in any acquisition decision.

## Repository Structure

```
Legacy-STR-AI/
├── README.md               ← You are here: mission and strategy
├── .gitignore
├── docs/
│   ├── ROADMAP.md          ← Major future development phases
│   └── DEAL_CRITERIA.md    ← Placeholder for acquisition & underwriting rules
├── src/                    ← Future application code (empty by design)
└── data/                   ← Future datasets & analysis outputs (empty by design)
```

## Guiding Principles for Future Development

1. **Multi-dimensional underwriting.** No single metric (yield, price, beauty) decides a deal; the scoring model must weigh the whole intersection.
2. **Markets first, properties second.** Market selection (where we'd actually want to own) precedes and constrains property search.
3. **Favorable terms are a first-class signal.** Seller-financing and creative-finance potential are actively detected, not discovered by accident.
4. **Human-in-the-loop for commitments.** AI finds, scores, and models; humans approve offers, contracts, and financing.
5. **Professional review is built in.** Tax and legal conclusions are always flagged for qualified professionals — the system drafts scenarios, it does not give tax advice.
6. **Independent system.** This project is fully separate from any other real estate system (including RE-Wholesale-AI); it has its own criteria, logic, and goals.

---

*This repository intentionally contains no scrapers, agents, integrations, databases, or production code yet. See `docs/ROADMAP.md` for the build-out plan.*

# Legacy-STR-AI — Development Roadmap

High-level phases for building the system. Each phase should be usable on its own before the next begins. Technical architecture decisions (languages, databases, hosting, agent frameworks) are deliberately **not** made here — they belong to the phase in which they're needed.

---

## Phase 0 — Foundation (current)

- [x] Define mission, strategy, and end goals (README)
- [ ] Finalize acquisition and underwriting rules in `DEAL_CRITERIA.md`
- [ ] Draft the family's market wishlist: regions/towns we would genuinely want to vacation in and own property in
- [ ] Identify candidate data sources (MLS/listing feeds, STR revenue data such as AirDNA-style datasets, permitting/regulatory sources)
- [ ] Document STR regulatory landscape for shortlisted markets

## Phase 1 — Market Selection

- [ ] Market-level scoring: desirability, STR legality/stability, tourism demand, seasonality, supply trends, price levels
- [ ] Regulatory risk assessment per market (permit caps, moratoriums, zoning)
- [ ] Produce a ranked shortlist of target markets combining family desirability with investment fundamentals

## Phase 2 — Property Discovery

- [ ] Ingest listing data for target markets
- [ ] Filter by property type, location quality, and price band
- [ ] Detect underpricing vs. market/intrinsic value
- [ ] Detect seller-motivation and creative-financing signals (extended days-on-market, price cuts, estates, absentee owners, free-and-clear ownership)

## Phase 3 — Underwriting & Scoring

- [ ] STR revenue modeling: occupancy, ADR, seasonality, comparable listings
- [ ] Full operating pro forma: expenses, management, capex reserves, net cash flow
- [ ] Financing scenarios: conventional vs. seller-financed vs. creative structures
- [ ] Tax scenario modeling (depreciation, cost segregation where applicable) — always flagged for professional review
- [ ] Family-utility scoring (personal use fit, travel logistics, legacy value)
- [ ] Combined intersection score per `DEAL_CRITERIA.md`

## Phase 4 — Acquisition Support

- [ ] Offer calculators tied to underwriting outputs
- [ ] Seller outreach and negotiation support, emphasizing terms (not just price)
- [ ] Deal tracking through diligence and closing
- [ ] Human approval gates before any offer or contract

## Phase 5 — Ownership Intelligence

- [ ] Post-acquisition performance tracking: actual vs. projected STR revenue and expenses
- [ ] Personal-use vs. rental calendar planning (with tax-treatment implications flagged)
- [ ] Long-term portfolio view: equity, cash flow, legacy planning notes
- [ ] Feedback loop: tune market and property scoring from actual results

---

## Non-Goals (all phases)

- Pure yield-maximization STR arbitrage in markets we wouldn't personally use
- Property management automation as a product
- Giving tax or legal advice — the system models scenarios and flags them for qualified professionals

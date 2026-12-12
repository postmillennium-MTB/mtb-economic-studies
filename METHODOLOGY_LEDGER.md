# Trail Investment ROI Calculator: Public Methodology & Audit Ledger

**Model version:** v2.3 (December 2026)
**Last checked against `index.html`:** 9 December 2026 (scenario outputs in Section 4 were re-run on that date)
**Source code and full documentation:** `github.com/postmillennium-MTB/mtb-economic-studies` (the README is the spec; this ledger is a one-page summary)
**Live tool:** `postmillenniumrenaissance.com/roi/`
**Accounting basis:** Nominal USD, imperial units (metric and exchange rates are display-only), undiscounted cash flows.

**If this ledger and the README ever disagree, the README and the code win.** This page does not repeat every number. Each row points to the README section that holds the evidence, so there is one place to update when a default changes.

---

## 1. How every figure is classified

| Tier | Meaning |
|---|---|
| **Published** | The number appears in a named source we have read. |
| **Derived** | Our arithmetic on published numbers. The inputs and the calculation are shown in the README. |
| **Judgment pick** | Chosen by the author to make the scenarios runnable. No source gives this number. Replace it with local data. |

Where a figure is Published or Derived, the source is not from Castle Rock or Colorado unless the row says so.

---

## 2. Parameter ledger

### Spending and visitors

| Parameter | Default (Cons. / Mod. / Opt.) | Tier | Basis and caveats | README |
|---|---|---|---|---|
| Spend per trip | $103 / $175 / $416 | $103 and $416 Published; $175 Judgment pick | $103 is the lowest figure in the TPL/IMBA 2025 review (Duluth, MN). $416 is that review's average across 50+ studies. $175 is near the $176 *per day* the report cites for Kingdom Trails, VT; per-day and per-trip are not like-for-like. These come from studies of out-of-town riders. | 7.1 |
| Overnight visitors spend 2× day visitors | 2× | Judgment pick | The one study that separates them (Duluth) shows about 1.86×. Used only to split the entered average; it never raises total spend. | 7.2, 6.3 |
| Lodging share of overnight spend | 27% | Derived | Duluth 26.8%, Chattanooga 25.0%, West Virginia 26.2%. None is in Colorado. | 7.9 |
| Out-of-town visitor share | 40% / 40% / 75% | Judgment pick | 40% is supported by one study (Chattanooga, 38% of visits). Published range is about 5% to 84%. **None measured in Castle Rock.** Four of the six comparison rows are secondhand citations. The 75% Optimistic value has no direct support; it sits between the Virginia Creeper and Kingdom Trails figures. | 7.8, 7.10 |
| Visitors per mile (full capacity) | 550 / 1,000 / 1,750 | Judgment pick | The one measured benchmark is Chattanooga at about 516 per mile (Derived). The defaults are about 1.1×, 1.9× and 3.4× that figure. | 7.11 |
| Trail length | 10 / 20 / 30 mi | Judgment pick | Scenario size, not a forecast. | 7.11 |
| Year-1 ramp fraction | 40% | Judgment pick | Case studies describe growth in words only. | 7.5 |
| Ramp-up length | 2 / 1 / 0 yrs (0 = full use from Day 1) | Judgment pick | | 7.5 |
| Annual visitor growth | 1% / 3% / 6% | Judgment pick | Market growth figures (Technavio, 2025) are an upper bound, not a local forecast. | 7.6 |

### Revenue and economic impact

| Parameter | Default | Tier | Basis and caveats | README |
|---|---|---|---|---|
| City sales tax rate | 4.25% | **Unverified for Castle Rock** | Entered as the city's own share of the combined rate. We have not checked this against a Town source. Verify before quoting it. | 3, 9 |
| Lodging tax rate | 6% | Published (local) | Town of Castle Rock; voter-approved November 2021, effective January 1, 2022. | 3, 9 |
| Economic multiplier (out-of-town spend) | 1.2× / 1.5× / 1.8× | Judgment pick | No published source located. Local resident spending uses 1.0× (Buning & Lamont, 2021). | 7.3 |
| Local capture rate | 70% (all scenarios) | Judgment pick | American Trails webinar rule of thumb: 70% for tourism, 80% for payroll-heavy operations (Archie, 2024). The slide gives no source. Applies to economic impact and jobs only, not tax revenue. | 7.3a |
| Homes affected / home value | 50, 100, 200 homes; $280K, $350K, $420K | Judgment pick | Illustrative by scenario. | 9 |
| Property value premium | 3% / 5% / 8% | 3–5% Published; 8% Judgment pick | Crompton & Nicholls (2019): 3–5% is the most common finding within about ½ mile. | 7.4 |
| Property tax rate | 1.0% / 1.2% / 1.4% | Judgment pick | Must be the Town's own share, not the full bill. | 6.6, 9 |
| Output per job | $87,500 | Derived | Median ($87,548) of 20 site-level output-per-job ratios from the TPL/IMBA 2025 tables. The report does not state this ratio. | 6.12 |

### Costs

| Parameter | Default | Tier | Basis and caveats | README |
|---|---|---|---|---|
| Build cost per mile | $35K / $45K / $55K | Judgment pick | Sits between the SLV GO toolkit ($15K–$40K, construction only) and the Singletracks 2026 contractor survey ($60K–$80K). | 7.11, 7.1 |
| Maintenance per mile per year | $1,500 / $2,500 / $3,000 | Judgment pick | Published: $1,200–$2,525 paved/mixed (American Trails, citing a 2007 Milwaukee County plan); about $3,000–$4,000 singletrack (Singletracks 5% rule). | 6.14 |
| Maintenance inflation | 2% / 3% / 4% | Judgment pick | Revenue is not inflated. | 7.7 |
| Grant share | 0% | Illustrative | User input. | 6.1 |

### Partnerships panel (separate model, `computeWhy()`)

| Parameter | Default | Tier | README |
|---|---|---|---|
| Volunteer value per hour | $36 | Published ($36.14/hr, Independent Sector, 2025, preliminary, rounded) | 6.14 |
| Volunteer productivity, hand-finishing share, volunteer hours, private capital, planning offset, maintenance done by volunteers, coordination cost, planning share, grant share | See README table | Judgment picks; no source located | 6.14 |

The Conifer High School cost figures ($71,000 vs. $239,000) come from a student newspaper article, not an audited bid. They are **not** inputs to any model.

---

## 3. Governing equations

Notation: `S` is the entered average spend per trip, `O` the out-of-town overnight share, `λ = 0.27` the lodging share, `k = 2` the overnight multiplier, `π` maintenance inflation, `g` visitor growth. Full derivations are in README Section 6.

**A. Visitors and spending (year *t*)**

- Out-of-town overnight share: `O = min(overnight, nonlocal)`. Locals are assumed not to rent lodging.
- Day and overnight spend, chosen so the average stays exactly `S`: `S_day = S / (1 + (k − 1)·O)`, `S_night = k · S_day`. With `k = 2` this is `S / (1 + O)`.
- Visitors: `V_t = miles × visitors_per_mile × R_t × (1 + g)^G_t`. `R_t` is the ramp fraction (40% in Year 1, linear to 100%); growth starts the year after ramp-up ends.
- Total spending equals `V_t × S`. Out-of-town spending is `V_t × [(nonlocal − O)·S_day + O·S_night]`; local spending is `V_t × (1 − nonlocal) × S_day`.

**B. Municipal revenue and cost**

- Revenue = sales tax rate × **all** spending (locals and lodging included) + lodging tax rate × `V_t·O·S_night·λ` + property premium revenue (`homes × home value × premium × property tax rate`, counted at the full rate entered, flat from Year 1).
- Economic impact = (out-of-town spending × multiplier + local spending × 1.0) × capture rate. Tax lines are not reduced by the capture rate.
- Cost = municipal capital share (`miles × build cost × (1 − grant)`) + maintenance `miles × maint × (1 + π)^(t−1)`, cumulated.
- **Breakeven** = first year cumulative revenue ≥ cumulative cost, searched out to year 65. This is the same cost series the chart draws.
- **10-year net return** = (10-year cumulative revenue − 10-year cumulative cost) ÷ municipal capital share.
- **Jobs** = economic impact in the first full-capacity year ÷ $87,500, rounded.

---

## 4. Expected outputs at the defaults (20-year horizon, no grant, USD)

Use these to confirm a copy of the tool matches this ledger. Re-run on 9 December 2026.

| Scenario | Breakeven | 10-year net return | Jobs (full-capacity year) |
|---|---|---|---|
| Conservative | Year 26 | −61% | 5 |
| Moderate (the default view) | Year 7 | +71% | 37 |
| Optimistic | Year 2 | +821% | 291 |

The Optimistic result stacks several judgment picks (3.4× the measured visitors per mile, 75% out-of-town, 1.8× multiplier, no ramp-up). Treat it as an upper bound, not a projection.

---

## 5. Known limitations

These are choices a reviewer could fairly question. README Section 9 has the full list.

1. **Spend applied to locals.** The entered average comes from studies of out-of-town riders and is applied to every visitor, including residents whose spending per trip is probably lower. This is generous.
2. **Local spending in impact and jobs.** Local residents' spending is counted at 1.0× (no multiplier) in economic impact and jobs. That is fair if they would otherwise have spent it outside town, and overstates impact if they would have spent it in town anyway. Excluding it would cut Moderate jobs from 37 to about 23 (README 7.8).
3. **Full property tax rate.** The tool counts whatever rate is entered as Town revenue. A town usually keeps only part of a property tax bill, so enter the Town's own share.
4. **Sales tax on all spending.** It is applied to lodging and to local residents' spending, which may have happened in town anyway. This overstates new sales tax revenue.
5. **Lodging share from non-Colorado studies.** Front Range hotel prices may differ.
6. **Local data is missing.** The out-of-town share and visitors per mile are not measured in Castle Rock. A trailhead zip-code survey, trail counters, or Strava Metro or Placer.ai data would replace both.
7. **Property premium flat from Year 1,** with no phase-in or appreciation, while maintenance inflates.
8. **Nothing is discounted,** and only direct municipal tax revenue is counted. Staff time, administration and liability are excluded.
9. **Omitted benefits:** healthcare savings, events, workforce attraction, stormwater and carbon value, consumer surplus and reduced road wear are left out (README Section 8).
10. **Partnerships model** compares delivery cost only. It does not use visitor revenue and does not model non-profit fees or liability beyond the coordination input.

---

## 6. Changelog

| Date | Change |
|---|---|
| 12 Dec 2026 (v2.3) | Partnerships: volunteer value updated to Independent Sector's 2025 figure ($36.14/hr, preliminary, April 2026); slider default $35 to $36. At the other defaults Option 2's 20-year municipal cost falls from $453,375 to $452,250. Every Partnerships slider now shows its basis (Published, Judgment pick or Illustrative) on screen. Main ROI model unchanged. |
| 9 Dec 2026 (v2.3) | Added local capture rate input (default 70%, from American Trails 2024). Economic impact and jobs fall (Moderate jobs 52 to 37, Conservative 7 to 5, Optimistic 416 to 291); breakeven and returns unchanged. Expected outputs re-run. |
| 9 Dec 2026 (v2.3) | Wording: local spending is counted at 1.0× in impact and jobs (not zero); added to limitations. No numbers changed. |
| 9 Dec 2026 (v2.3) | Ramp-up defaults changed to 2 / 1 / 0 years (was 3 / 2 / 1). Expected outputs re-run. |
| December 2026 (v2.3) | Ledger restructured: three-tier labels only, "Calibrated" wording removed, sales tax flagged as unverified, rows added for visitors per mile, miles, homes, property tax, growth, inflation and Partnerships, expected outputs and limitations added, README section references added. |
| December 2026 (v2.3) | Breakeven and 10-year return use cumulative cost (capital plus maintenance). Overnight spend split no longer adds an uplift on top of the entered average. Defaults updated (README Section 9). |

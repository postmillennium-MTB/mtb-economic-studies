# Trail Investment ROI Calculator: working notes for Claude

A single-file tool (`index.html`): markup, CSS, JavaScript and data in one file, no build step and no dependencies. Part of Post Millennium Renaissance; it runs inside an iframe on postmillenniumrenaissance.com/roi/. See the `pmr-build-standard` skill for architecture and audit rules.

## Who you are working with

Jon has no coding background and edits through GitHub's web UI. Deliver complete files, not diffs. Name what a choice costs, not only what it buys. Ask before restructuring.

## Transparency rules (a park director should be able to audit every number)

- **README Section 6 is the spec for the calculations.** If you change any formula, constant or default in `index.html`, change the README formula, the inputs table and the scenario tables in the same PR. Section 6.14 covers the Partnerships panel (`computeWhy()` and `WHY_INPUTS`). Never leave a calculation that the README does not spell out.
- **Label every figure as published, derived or a judgment pick.** Do not write "calibrated", "consistent with" or "reflects the regional average" unless the cited source actually gives the number. Check the source text before citing it. Section 9 keeps the table of which figures are published and which are judgment picks: update it when a default changes.
- **Breakeven and 10-year net return use cumulative cost (capital share plus maintenance), the same series the chart's Total Cost line draws.** The headline and the chart must never use different definitions. Dollars are nominal and not discounted; say so wherever a result is described.
- **Known open items:** (1) the tool applies the entered average spend, which comes from studies of out-of-town riders, to all visitors including locals (README Section 9, item 8); (2) the tool counts the full property tax rate entered as municipal revenue, so users must enter the town's own share; (3) the lodging share (27%) is from non-Colorado studies; (4) economic impact and jobs count local residents' spending at 1.0× (README 7.8), which overstates impact if residents would have spent it in town anyway. The 70% capture rate (README 7.3a) is a judgment pick from one webinar slide and applies to impact and jobs only, never to tax revenue.

## Print report budget

The report is 3 pages (6 with Partnerships open) and each must fit one sheet on Letter and A4. Measured December 2026 with headless Chrome at the print width (698 px): page 1 content ends at about 790 px by default and about 925 px in the worst case (30 years, 50% grant, AUD, both units, overnight above out-of-town); on Letter, content ending at about 930 px still fit and about 950 px spilled the footer onto a fourth sheet (A4 is taller), so keep page 1 under about 930 px. Page 3 ends at about 840 px. Before changing anything on page 1, re-test the worst case on both papers. The Active assumptions grid is the main lever: a long label or value that wraps adds about 17 px to a whole row of three.

## Sourcing

Never invent a figure or a URL. A gap beats a guess. Every benchmark traces to a named source (README sections 7 and 12). Say plainly when a figure is an estimate or a judgment pick.

## Kept in step with the other copy of the Why / Partnerships model

The Partnerships comparison (Option 1 municipal-only vs Option 2 with a non-profit) exists in two tools that are maintained separately and must not drift apart:

| Tool | Repo | Where it lives |
|---|---|---|
| Trail Investment ROI Calculator | `postmillennium-MTB/mtb-economic-studies` | the **Partnerships** button and panel |
| Trail Advocacy Atlas | `postmillennium-MTB/Trail-Advocacy-Atlas` | the **Why** tab (`#why`) |

**What must stay identical in both:**
- `computeWhy()`: the cost model. As of October 2026 the two copies are identical apart from comments and quote style.
- `WHY_INPUTS`: every slider's `min`, `max`, `step` and `value`. Also identical as of October 2026. Hint wording may differ, but any figure quoted in a hint may not.
- Each `WHY_INPUTS` entry's `basis` (`published`, `judgment` or `illustrative`) and the source named in its `basisNote` (added December 2026 in both repos; note wording may differ).
- The funding-source and warning-flag rules (the ROI Calculator keeps them in `WHY_FUNDING` and `whyFlags`; the Atlas implements the same logic inside its own render code and has no such registries).
- Sourced figures: professional singletrack **$60,000–$80,000 per mile** (Singletracks.com contractor survey, April 2026), routine maintenance **$1,200–$2,525 per mile per year** for paved and mixed-surface trails (American Trails, quoting a 2007 Milwaukee County plan) and about **$3,000–$4,000** for singletrack (Singletracks' 5%-of-build-cost rule), the SLV GO toolkit's **$15,000–$40,000 per mile** typical singletrack construction as the lower published benchmark, volunteer time **$36.14/hr** (Independent Sector, 2025, preliminary, published April 2026; slider default $36; state values in the hint: Mississippi $28.39, Washington $42.98, Washington DC $54.77, Colorado $39.99).
- The caveats section heading, **"Data sources & methodology notes"**, and the substance of its paragraphs (the ROI Calculator shows it as a fold, the Atlas as a section).

**What is allowed to differ:** layout and styling, the surrounding page chrome (the ROI Calculator's scenario buttons, currency and unit switcher and print report do not exist in the Atlas), and sentence-level wording that does not change a figure or a claim.

**Rule for every session:** if you change anything in the lists above in one repo, say so in your handover and either make the same change in the other repo in the same working session or tell Jon exactly what is left to port. Never fix a figure or a source in one copy and leave the other stale. Before a PR that touches the Why / Partnerships model, compare `computeWhy()` and the `WHY_INPUTS` numbers against the other repo.


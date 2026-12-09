# Trail Investment ROI Calculator — Public Methodology & Audit Ledger

**Model Version:** v2.3 (December 2026)  
**Source Code & Documentation:** `github.com/postmillennium-MTB/mtb-economic-studies`  
**Live Tool:** `postmillenniumrenaissance.com/roi/`  
**Accounting Basis:** Nominal USD, imperial units (metric/FX are display-only conversions), undiscounted cash flows.

---

## 1. Parameter Provenance Ledger

Every benchmark and default in the model is classified into one of three tiers:
* **Published Benchmark:** Directly reported in peer-reviewed or practitioner literature.
* **Author Derivation:** Computed directly from published site tables or multi-study datasets.
* **Judgment Pick:** Selected by the author to bound plausible scenarios where no single standard exists.

| Parameter / Constant | Value / Default | Classification | Primary Source & Audit Notes |
|---|---|---|---|
| **Conservative Spend / Trip** | `$103` | Published Benchmark | Savolt (2017), Duluth, MN; lowest per-trip figure in TPL/IMBA (2025) meta-analysis. |
| **Moderate Spend / Trip** | `$175` | Judgment Pick | Calibrated near Kingdom Trails, VT (`$176/day` in TPL/IMBA 2025; per-day vs. per-trip basis noted). |
| **Optimistic Spend / Trip** | `$416` | Published Benchmark | Mean expenditure per visit across 50+ studies in TPL/IMBA (2025) (study range: `$103–$1,107`). |
| **Overnight Spend Ratio** | `2.0×` day spend | Judgment Pick | Rounded from Savolt (2017) Duluth data (`$803.80` overnight vs. `$431.77` day = `1.86×`). Used only to partition the entered average spend; never increases total spend. |
| **Lodging Share of Overnight Spend** | `27%` (`0.27`) | Author Derivation | Derived from Savolt (2017) Duluth (`$215.72 / $803.80 = 26.8%`), corroborated by SORBA Chattanooga (`25.0%`) and WV (`26.2%`). Non-Colorado data; replace with local hotel data where available. |
| **Local Spending Multiplier** | `1.0×` (recirculated) | Methodological Standard | Savolt (2017); Buning & Lamont (2021). Local resident spending substitutes for existing local expenditure and receives no multiplier amplification. |
| **Out-of-Town Multiplier** | `1.2× / 1.5× / 1.8×` | Judgment Pick | Slider range `1.0×–2.5×`. Represents regional input-output (IMPLAN-style) ripple effects on net-new visitor dollars. |
| **Out-of-Town Visitor Share** | `40% / 40% / 75%` | Judgment Pick | Supported by UT Chattanooga (`38%` of visits) and SORBA Chattanooga (`35%` non-county). Published range spans `~5%` (IMBA local planning rule) to `84%` (Kingdom Trails). |
| **Output per Job Supported** | `$87,500` | Author Derivation | Median (`$87,548`) of 20 site-level `Economic Output ÷ Jobs` ratios computed from TPL/IMBA (2025) site tables (IQR: `$81,154–$101,205`; range: `$75,389–$128,426`). |
| **Property Value Premium** | `3% / 5% / 8%` | Published / Judgment | `3–5%` is the consensus empirical range for homes within `½ mile` (Crompton & Nicholls, 2019); `8%` (Optimistic) is a judgment pick within the `3–15%` literature span. |
| **Pro Singletrack Build Cost** | `$60K–$80K / mi` | Published Benchmark | Singletracks.com contractor survey (April 2026). SLV GO Toolkit (c. 2021) reports `$15K–$40K/mi` typical natural-surface construction-only (`<$5K/mi` with skilled volunteers). Scenario defaults (`$35K / $45K / $55K`) are judgment picks. |
| **Annual Maintenance / Mile** | `$1.5K / $2.5K / $3.0K` | Judgment Pick | Informed by American Trails / Milwaukee County (`$1,200–$2,525/mi/yr` paved/mixed) and Singletracks (`5%` of build cost/yr, or `~$3,000–$4,000/mi/yr` for singletrack). |
| **Year-1 Ramp-Up Fraction** | `40%` (`0.40`) | Judgment Pick | Linear ramp from `40%` in Year 1 to `100%` at `rampup` end; qualitative case studies (Blue Derby, Kingdom Trails, Duluth) do not publish a specific Year-1 percentage. |
| **Volunteer Labor Rate (Partnerships)** | `$35 / hr` | Published Benchmark | Rounded from Independent Sector (2025) national volunteer time valuation (`$34.79/hr` for 2024), discounted by productivity (`60%` default) and capped at hand-finishing share (`35%` default). |
| **Municipal Tax Rates (Defaults)** | `4.25%` sales / `6.00%` lodging | Local Calibration | Calibrated to Town of Castle Rock, CO municipal shares (6% voter-approved lodging tax effective Jan 1, 2022). Users must enter municipality-retained shares only. |

---

## 2. Core Governing Equations

### A. Visitor & Spending Partition (Year $t$)
* **Effective Out-of-Town Overnight Share:**  
  $$O = \min(\text{overnight},\ \text{nonlocal})$$  
  *(Local residents are assumed not to rent commercial lodging.)*
* **Day vs. Overnight Per-Visit Spend (preserving entered blended average $S$):**  
  $$S_{\text{day}} = \frac{S}{1 + (2 - 1)O} = \frac{S}{1 + O}, \qquad S_{\text{overnight}} = 2\,S_{\text{day}}$$
* **Annual Visitors ($V_t$):**  
  $$V_t = (\text{miles} \times \text{visitors\_per\_mile}) \times R_t \times (1 + g)^{G_t}$$  
  where $R_t = 1$ for $t > \text{rampup}$ (or $\text{rampup}=0$), $R_1 = 0.40$ for $\text{rampup}=1$, and $R_t = 0.40 + 0.60\frac{t-1}{\text{rampup}-1}$ otherwise; $G_t = \max(0, t - \text{rampup})$ for $\text{rampup} > 0$, or $t - 1$ for $\text{rampup} = 0$.
* **Out-of-Town vs. Local Expenditure:**  
  $$E_{\text{nonlocal},t} = V_t \Big[(\text{nonlocal} - O)S_{\text{day}} + O\,S_{\text{overnight}}\Big], \qquad E_{\text{local},t} = V_t (1 - \text{nonlocal})S_{\text{day}}$$

### B. Municipal Revenue, Economic Impact & Costs (Year $t$)
* **Direct Municipal Tax Receipts:**  
  $$\text{MuniRev}_t = \underbrace{(E_{\text{nonlocal},t} + E_{\text{local},t})\,\tau_{\text{sales}}}_{\text{Municipal Sales Tax}} + \underbrace{(V_t \cdot O \cdot S_{\text{overnight}} \cdot 0.27)\,\tau_{\text{lodging}}}_{\text{Municipal Lodging Tax}} + \underbrace{(\text{homes} \cdot \text{homeval} \cdot \text{prem} \cdot \tau_{\text{prop}})}_{\text{Incremental Property Tax}}$$
* **Total Local Economic Impact:**  
  $$\text{EconImpact}_t = (E_{\text{nonlocal},t} \times \text{multiplier}) + (E_{\text{local},t} \times 1.0)$$
* **Cumulative Municipal Cost & Breakeven:**  
  $$C_{\text{muni},0} = (\text{miles} \times \text{buildcost})(1 - \text{grant}), \qquad \text{Maint}_t = (\text{miles} \times \text{maint})(1 + \pi)^{t-1}$$  
  $$\text{CumCost}_t = C_{\text{muni},0} + \sum_{k=1}^{t} \text{Maint}_k, \qquad \text{Breakeven} = \min\left\{t \le 65 : \sum_{k=1}^{t} \text{MuniRev}_k \ge \text{CumCost}_t\right\}$$
* **10-Year Net Return & Mature-Year Jobs:**  
  $$\text{ROI}_{10} = \frac{\sum_{k=1}^{10} \text{MuniRev}_k - \text{CumCost}_{10}}{C_{\text{muni},0}} \times 100\%, \qquad \text{Jobs} = \text{round}\left(\frac{\text{EconImpact}_{\text{mature}}}{\$87,500}\right)$$

---

## 3. Structural Simplifications & Exclusions

1. **Sales Tax on Local Spending:** Municipal sales tax is collected on all trail-related spending, including local resident spending (which is not discounted for local expenditure substitution on the tax line, though it receives a `1.0×` multiplier on the economic-impact line).
2. **Immediate Flat Property Tax Uplift:** Incremental property tax revenue is modeled at full value from Year 1 without phase-in or future appreciation, whereas maintenance costs compound with inflation.
3. **Omitted Non-Tax Benefits:** Avoided healthcare costs, event spikes, workforce/resident attraction, stormwater/carbon value, consumer surplus, and reduced road wear are excluded from the financial model to keep municipal fiscal projections conservative.
4. **Partnerships Cost Model Independence:** The Partnerships drawer evaluates delivery and lifecycle cost allocation (`computeWhy()`) independently of visitor revenue, applying identical public grant eligibility to both options and capping volunteer labor credits at the hand-finishing share of construction.

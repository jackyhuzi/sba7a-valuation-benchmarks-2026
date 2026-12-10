# 2026 US Small Business & Practice Valuation Multiples (SBA 7(a) SOP 50 10 8 Dataset)

Open structured dataset (CSV + JSON + Frictionless Data `datapackage.json`) covering **32 US main-street, home-service, and healthcare practice acquisition verticals** under **SBA SOP 50 10 8** underwriting rules.

Maintained by [SBA7aCalc.com](https://sba7acalc.com/) — browser-local SBA 7(a) acquisition underwriting calculators with zero email gate and zero lead selling.

- **Canonical Dataset Page (HTML + Interactive Table):** [sba7acalc.com/benchmarks/us-small-business-valuation-multiples-2026/](https://sba7acalc.com/benchmarks/us-small-business-valuation-multiples-2026/)
- **Direct CSV Endpoint:** `https://sba7acalc.com/benchmarks/us-small-business-valuation-multiples-2026.csv`
- **Direct JSON Endpoint:** `https://sba7acalc.com/benchmarks/us-small-business-valuation-multiples-2026.json`
- **License:** Creative Commons Attribution 4.0 International (`CC BY 4.0`)

---

## Selected Industry Benchmarks (10 of 32 Verticals)

All 32 verticals are included in `us-small-business-valuation-multiples-2026.csv` and `us-small-business-valuation-multiples-2026.json`.

| Industry Vertical | Typical Valuation Range | Reference Deal Size | Broker SDE | Replacement GM Pay | Annual Maint. CapEx | Interactive Model |
| :--- | :--- | ---: | ---: | ---: | ---: | :--- |
| **Dental Practice** | 65%–85% of Collections (4.0x–6.0x EBITDA) | $950,000 | $310,000 | $140,000 | $22,000 | [Dental Practice Calculator](https://sba7acalc.com/industries/dental-practice-valuation-calculator/) |
| **Veterinary Practice** | 4.5x–7.0x Adjusted EBITDA | $1,450,000 | $390,000 | $145,000 | $25,000 | [Veterinary Calculator](https://sba7acalc.com/industries/veterinary-practice-valuation-calculator/) |
| **HVAC Business** | 3.0x–4.8x SDE | $1,400,000 | $410,000 | $105,000 | $38,000 | [HVAC Valuation Calculator](https://sba7acalc.com/industries/hvac-business-valuation-calculator/) |
| **Plumbing Business** | 2.8x–4.5x SDE | $1,150,000 | $350,000 | $95,000 | $32,000 | [Plumbing Calculator](https://sba7acalc.com/industries/plumbing-business-valuation-calculator/) |
| **Pest Control Business** | 1.0x–1.5x Recurring Rev (4.0x–6.0x EBITDA) | $1,200,000 | $315,000 | $85,000 | $22,000 | [Pest Control Calculator](https://sba7acalc.com/industries/pest-control-business-valuation-calculator/) |
| **Accounting & CPA Firm** | 0.9x–1.3x Gross Billings (3.2x–4.8x SDE) | $880,000 | $295,000 | $110,000 | $8,000 | [CPA Firm Calculator](https://sba7acalc.com/industries/accounting-cpa-firm-valuation-calculator/) |
| **Auto Repair Shop** | 2.6x–4.0x SDE | $890,000 | $285,000 | $85,000 | $22,000 | [Auto Repair Calculator](https://sba7acalc.com/industries/auto-repair-shop-valuation-calculator/) |
| **Landscaping & Lawn Care** | 2.5x–4.2x SDE | $980,000 | $310,000 | $85,000 | $42,000 | [Landscaping Calculator](https://sba7acalc.com/industries/landscaping-business-valuation-calculator/) |
| **MedSpa & Aesthetic Salon** | 3.0x–5.0x Adjusted EBITDA | $1,150,000 | $335,000 | $95,000 | $32,000 | [MedSpa Calculator](https://sba7acalc.com/industries/hair-salon-medspa-valuation-calculator/) |
| **B2B SaaS & Digital Agency** | 3.2x–5.5x SDE | $1,350,000 | $360,000 | $100,000 | $8,000 | [B2B SaaS Calculator](https://sba7acalc.com/industries/b2b-saas-agency-valuation-calculator/) |

---

## Core SBA SOP 50 10 8 Acquisition Underwriting Formulas

SBA Preferred Lenders (PLPs) do not underwrite directly off a broker's headline Seller's Discretionary Earnings (SDE). The formulas below mirror standard SOP 50 10 8 credit-committee screens:

### 1. Minimum Equity Injection & Full-Standby Seller Note Cap
- **Total Project Cost (`TPC`)** = Purchase Price + Financed Working Capital + Closing/Appraisal/Legal Costs + Financed SBA Guarantee Fee.
- **Total Required Equity** `>= 10.0%` of `TPC` for a complete change of ownership.
- **Buyer Unborrowed Hard Cash Floor** `>= 5.0%` of `TPC` (at least half of the 10% minimum equity must come from buyer cash or qualifying ROBS/equity).
- **Full-Standby Seller Note Cap** `<= 5.0%` of `TPC` may count toward the 10% equity requirement **only** if placed on **full standby (zero principal and zero interest payments)** for the **entire life of the SBA 7(a) loan** (typically 10 years for goodwill-heavy acquisitions).

### 2. Broker SDE to Bankable Post-GM CFADS
```text
Bankable CFADS = Tax-Return Verified SDE
                 - Market-Rate Replacement Operator / GM Salary (if absentee or replacing working seller)
                 - Annual Maintenance CapEx (fleet, dental chairs, equipment replacement)
```

### 3. Debt Service Coverage Ratio (DSCR)
```text
DSCR = Bankable CFADS / (Annual SBA 7(a) Debt Service + Annual Amortizing Seller Note Debt Service)
```
- **SBA SOP Minimum:** `1.15x` historical and projected global DSCR.
- **Typical PLP Credit-Committee Floor:** `1.25x+` on tax-return-verified numbers (IRS Form 1120-S / 1065).

---

## Programmatic Usage

### Python (`pandas`)
```python
import pandas as pd

url = "https://sba7acalc.com/benchmarks/us-small-business-valuation-multiples-2026.csv"
df = pd.read_csv(url)

df["implied_sde_multiple"] = (df["default_purchase_price_usd"] / df["default_sde_usd"]).round(2)
df["bankable_cfads_proxy"] = (
    df["default_sde_usd"]
    - df["default_replacement_gm_salary_usd"]
    - df["default_annual_maintenance_capex_usd"]
)
print(df[["industry", "implied_sde_multiple", "bankable_cfads_proxy"]].head(10))
```

### JavaScript (`fetch`)
```javascript
const resp = await fetch("https://sba7acalc.com/benchmarks/us-small-business-valuation-multiples-2026.json");
const data = await resp.json();
console.log(`Loaded ${data.industries.length} verticals updated ${data.updated}`);
```

---

## Related Open Underwriting Calculators

- [SBA 7(a) SOP 50 10 8 Loan & DSCR Calculator](https://sba7acalc.com/calculators/sba-7a-loan-calculator/)
- [Working Capital Peg & Day-1 Liquidity Calculator](https://sba7acalc.com/calculators/working-capital-peg-calculator/)
- [SBA 7(a) vs. SBA 504 Real-Estate Acquisition Comparison](https://sba7acalc.com/calculators/sba-7a-vs-504-calculator/)
- [50-State SBA 7(a) Acquisition Calculators Directory](https://sba7acalc.com/states/)

---

## Citation

> SBA7aCalc.com (2026). *US Small Business & Practice Valuation Multiples and SBA 7(a) SOP 50 10 8 Benchmarks*. Retrieved from https://sba7acalc.com/benchmarks/us-small-business-valuation-multiples-2026/ (CC BY 4.0).

*Disclaimer: Educational financial modeling and pre-LOI diligence benchmarks only. Not legal, CPA, tax, or lending advice.*

# Income Tax Calculator — FY 2025-26 (AY 2026-27)

Free income tax calculator for India. New vs Old regime compare, slab-wise
breakdown, Section 87A rebate, marginal relief, surcharge & 4% cess.
Single self-contained `index.html` — no external dependencies except the
Adsterra ad script (same as Ram's other tools).

## Files

- `index.html` — the tool (English-first UI + Hindi labels, "By Mahesh Kumar")
- `tests/test-tax.js` — Node tests (16 cases, 26 assertions). Run: `node tests/test-tax.js`

## Verified facts (Budget 2025, FY 2025-26 / AY 2026-27)

Sources checked 7 Dec 2026: Economic Times, Quicko, Bajaj Finserv, SBI General.

- **New regime slabs:** 0–4L nil · 4–8L 5% · 8–12L 10% · 12–16L 15% · 16–20L 20% · 20–24L 25% · 24L+ 30%
- **Old regime slabs:** nil to ₹2.5L (<60) / ₹3L (60–79) / ₹5L (80+); 5% to ₹5L; 20% to ₹10L; 30% above
- **Standard deduction:** New ₹75,000 · Old ₹50,000 (salaried/pension only)
- **Section 87A rebate:** New — taxable income ≤ ₹12L, max ₹60,000 · Old — ≤ ₹5L, max ₹12,500
- **Marginal relief (new regime only):** tax cannot exceed income above ₹12L
- **Surcharge:** >₹50L 10% · >₹1Cr 15% · >₹2Cr 25% · >₹5Cr New 25% (capped) / Old 37%
- **Health & Education Cess:** 4% on (tax + surcharge), both regimes
- FY 2026-27 slabs are the same (Budget 2026 changed nothing).

## Verified examples

- ₹12,00,000 salary (new) → tax **₹0** (taxable ₹11,25,000, slab ₹52,500, rebate ₹52,500)
- ₹12,75,000 salary (new) → tax **₹0** (taxable exactly ₹12L, slab ₹60,000, rebate ₹60,000)
- ₹15,00,000 salary (new) → tax **₹97,500** (slab ₹93,750 + cess ₹3,750)
- ₹15,00,000 salary (old, deductions ₹5.75L) → tax **₹91,000** — Old wins by ₹6,500
- ₹12,76,000 salary (new) → tax **₹1,040** (marginal relief caps tax at ₹1,000 + cess ₹40)

## Features

- Gross income input + preset chips (₹5L / ₹10L / ₹12L / ₹12.75L / ₹15L / ₹20L / ₹50L)
- Income type: Salaried/Pension (standard deduction) vs Other income (none)
- Age group: Below 60 / 60–79 / 80+ (old regime slabs only)
- Old-regime deductions with legal caps: 80C ₹1.5L · 80D ₹25k/₹50k · HRA · home loan 24(b) ₹2L · NPS 80CCD(1B) ₹50k
- Output: total tax, effective rate, in-hand yearly/monthly, slab-wise breakdown,
  New vs Old side-by-side comparison table + verdict (which regime saves how much)
- Slab reference tables + 6 explainer boxes (₹12.75L zero tax, marginal relief, regime choice, 80C, standard deduction, disclaimer)

## Ads

- Adsterra Native Banner **32501604** included (snippet copied from password-generator).
- Adsterra Social Bar **32501605**: ID is confirmed active on the account, but no Social
  Bar embed snippet exists in any tool file in the workspace, so no snippet was invented.
  Add it from the Adsterra dashboard when publishing.

## Publish (parent's step — NOT done here)

1. Create empty public repo `income-tax-calculator` on github.com (browser)
2. Push this folder via the GitHub connector (needs Ram's approval card)
3. Enable Pages (main / root) and verify live at
   https://abcd842323-spec.github.io/income-tax-calculator/

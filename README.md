# Statutory-to-GAAP & Related-Party Reporting

**Live demo:** https://statutory-gaap-demo.vercel.app

A quarter-end reporting package for an illustrative health insurer (Harbor Health Plan, Inc.) with wholly owned affiliates and venture fund investments. It mirrors the work of an insurer's financial reporting team: rolling forward strategic fund investments, confirming intercompany balances, preparing a related-party disclosure exhibit, and reconciling statutory (NAIC SAP) results to US GAAP.

All data is synthetic, in $000s, as of 30 Sep 2026.

## What's inside

| Schedule | What it shows |
|---|---|
| Fund roll-forward | 4 venture fund LP interests: capital calls, distributions, fair-value changes and unfunded commitments, tied to GP capital account statements |
| Related parties | Affiliate transaction log, intercompany confirmations, and a disclosure exhibit with a materiality test (SSAP 25 / ASC 850) |
| Statutory balance sheet | Admitted assets, liabilities and capital & surplus |
| Surplus to GAAP equity | $2.10B statutory surplus bridged to $2.21B US GAAP equity across 8 basis differences |
| Net income bridge | Statutory net income to US GAAP net income |
| Control checks | 6 checks; two exceptions are planted to show the review workflow |

## Key basis differences

- **Non-admitted assets** (aged receivables, prepaids, furniture and equipment, excess goodwill and DTA) are charged to statutory surplus but recognized under GAAP.
- **Bonds** are carried at amortized cost for statutory reporting and at fair value (AFS, through AOCI) under GAAP.
- **Unaudited fund interests** are non-admitted under SSAP 48 but carried at NAV under GAAP.
- **Fair-value changes on fund interests** flow through statutory surplus but through GAAP net income.

## Files

- `index.html`: interactive demo (edit the highlighted inputs and every schedule recalculates)
- `Statutory_GAAP_Related_Party_Model.xlsx`: companion Excel model with live formulas and a Checks tab

## Run locally

Open `index.html` in a browser. No build step.

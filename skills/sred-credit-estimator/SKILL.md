---
name: sred-credit-estimator
description: >-
  Estimate Canadian federal and provincial SR&ED (RS&DE) investment tax credits (ITCs)
  for salaries, contractors, materials, and capital expenditures across Canadian
  provinces (Ontario, Quebec, BC, Alberta, etc.). Use when a founder, CTO, accountant,
  or developer asks "how much SR&ED credit would we get", "estimate our SR&ED refund",
  "calculate SR&ED ITC for $X salary", or wants a quick federal + provincial SR&ED
  tax credit calculation.
---

# SR&ED Credit Estimator

Use the `estimate_sred_credit` tool from the `simplifiedclaim` MCP server to compute accurate Canadian federal and provincial SR&ED investment tax credit estimates rather than doing manual back-of-the-envelope math.

## Workflow

1. Gather or confirm the minimum inputs needed for a stateless estimate:
   - **Province(s)** where the R&D work is performed (for example `ON`, `QC`, `BC`, `AB`).
   - **Eligible expenditures**: salaries (amount and SR&ED allocation percentage), arm's-length or non-arm's-length Canadian contractors, materials, and capital if applicable.
   - **Corporation status & fiscal year**: default to CCPC (`ccpcStatus: true`), `proxy` overhead method, and the current calendar fiscal year unless the user specifies otherwise, and state your assumptions clearly.
2. Call `estimate_sred_credit` with the inline inputs (omit `fiscalYearId` for stateless what-if scenarios).
3. Present a concise breakdown showing eligible expenditures, proxy amount, federal refundable/non-refundable ITC, provincial refundable/non-refundable credits, and total ITC.
4. Offer to refine the estimate (for example, adjusting allocation percentages, specified-employee rules, non-CCPC rates, or grants) or to run an eligibility check with `sred-eligibility-screener`.

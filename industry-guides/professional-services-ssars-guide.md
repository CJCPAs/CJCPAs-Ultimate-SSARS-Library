# Professional Services Industry SSARS Guide

*Educational only, provided "as is." Not professional advice. See the [full disclaimer](../README.md#%EF%B8%8F-important-disclaimer).*

## Overview

Law firms, engineers, architects, consultants, marketing agencies, and accounting firms sell time and expertise. They have little inventory and few fixed assets. What goes wrong is revenue timing, unbilled work, client money, and owner pay.

---

## Types of Entities

| Entity | Watch for |
|--------|-----------|
| **Law firms** | Trust accounts, contingent fees, advanced client costs; most use cash or tax basis |
| **Architects and engineers** | Long fixed-fee contracts, subconsultants, change orders |
| **Consultants** | Milestone and success fees, reimbursed travel |
| **Marketing agencies** | Whether media purchases are gross or net |
| **IT services** | Resale of licenses, multi-year support, prepaid blocks of hours |
| **Accounting firms** | Seasonal unbilled work, retirement payments to former partners |

---

## Choose the Framework First

Many professional firms keep books on the **cash or income tax basis**. That is acceptable if the statements are labeled that way, the basis is described, and the report has the required paragraph. It becomes a problem when cash-basis numbers are labeled GAAP. In that case receivables, unbilled work, and accrued costs are all missing. See [AR-C 80, special purpose frameworks](../sections/AR-C-80-Compilation-Engagements.md#compilation-report---special-purpose-framework).

The rest of this guide assumes GAAP.

---

## Critical Accounting Areas

### 1. Revenue (ASC 606)

| Fee type | Usual treatment |
|----------|-----------------|
| **Hourly** | Over time as work is done. If billing matches value delivered, many firms recognize the amount they have the right to invoice |
| **Fixed fee** | Over time if a criterion is met (for example, the client receives the benefit as you work, or the work has no alternative use and there is a right to payment for work to date). Measure progress, often by hours |
| **Retainer: security deposit** | Liability until earned or refunded |
| **Retainer: standing ready** | Over the service period, usually evenly |
| **Success or contingent fee** | Variable consideration. Include it only to the extent it is **probable** that a significant reversal will not occur (ASC 606-10-32-11) |
| **Reimbursed expenses** | Gross revenue if the firm controls the good or service before passing it on (principal). Net if it only arranges it (agent) |

**Fixed-fee example.** An engineer agrees to a design for $120,000 and expects 600 hours. At year end 210 hours are done, and $50,000 has been billed.

| | |
|---|---:|
| Progress: 210 / 600 | 35% |
| Revenue: $120,000 x 35% | $42,000 |
| Billed | 50,000 |
| **Contract liability** | **$8,000** |

If the client recorded the $50,000 billed as revenue, income is overstated by $8,000. If hours are now expected to reach 700, progress is 210 / 700 = 30%, and revenue to date is only $36,000. **Always ask for the updated estimate, not the original budget.**

### 2. Unbilled Work

Time records at standard rates are not an asset at that value. Reduce them to what will be billed and collected.

**Example.** At December 31 a firm has 800 unbilled hours at a $250 standard rate, or $200,000. It has billed 88% of standard over the past two years.

$200,000 x 88% = **$176,000**. The other $24,000 is a reduction of revenue, not bad debt expense.

Unbilled amounts are a **receivable** if only the passage of time stands between the firm and payment. Otherwise they are a **contract asset**. Hours older than 90 days need a specific question: "Why has this not been billed?"

### 3. Credit Losses (ASC 326)

Receivables and contract assets from customers need an allowance for expected losses. Fee disputes that lead to discounts are price concessions (less revenue). Inability to pay is a credit loss.

For years beginning after December 15, 2025, an entity may elect to assume that conditions at the balance sheet date do not change over the life of *current* receivables and contract assets. A nonpublic entity that makes that election may also elect to consider cash collected after year end ([ASU 2025-05](https://storage.fasb.org/ASU%202025-05.pdf)). Both must be disclosed. Professional firms often benefit from this because their receivables turn within a few months.

### 4. Contingent Fees (Law Firms)

Under GAAP, a contingent fee is usually fully constrained until the case is resolved or close to it: one case, one uncertain outcome, controlled by others. After a signed settlement, consider what is still uncertain: court approval, liens, the time for appeal.

**Example.** A firm has a 1/3 fee in a case with an estimated value of $900,000. The $300,000 is **not** recorded at year end while the case is headed to trial. If a $750,000 settlement was signed December 20 and only payment remains, the $250,000 fee is recorded in December.

### 5. Advanced Client Costs

Firms that pay filing fees, experts, and depositions for contingent cases expect to be repaid from recoveries. We did not find GAAP guidance specific to these costs. Whether they are assets is a judgment that depends on the right to be repaid and the likelihood of recovery.

- If recorded as receivables, they need a realistic allowance. Look at the firm's history by type and age of case.
- Costs in closed or lost cases are written off.
- **Tax is different.** The IRS position is that these advances are generally loans, not deductions when paid. A Ninth Circuit case went the other way on certain fee contracts (*Boccardo*; see [CLA](https://www.claconnect.com/resources/articles/tax-treatment-of-attorney-litigation-expenses) and [Withum](https://www.withum.com/resources/understanding-advanced-client-costs-a-tax-perspective-for-attorneys/)). Do not assume the tax return matches the books.

**Example.** Costs advanced total $140,000. By age: $60,000 under one year, $50,000 at one to three years, $30,000 over three years. The firm's own write-off history by group is 5%, 15%, and 40%. The allowance is $3,000 + $7,500 + $12,000 = **$22,500**, for a net of $117,500.

### 6. Client Trust Accounts

Client money held in trust (IOLTA accounts for lawyers) **belongs to the client**.

- It is never revenue and never the firm's operating cash. If shown on the balance sheet, show an equal liability. Many firms leave it out and disclose it. Follow one policy.
- The bank balance, the ledger, and the total of client balances should all agree. A shortage may be theft. Handle it under [fraud guidance](../advanced-topics/fraud-guidance.md), not as a rounding difference.

A review does not test trust-account compliance. Say so if the client thinks it does.

### 7. Owner Compensation

| Structure | Usual presentation |
|-----------|--------------------|
| Corporation (including S corporation) | Salary is expense. Distributions reduce equity |
| Partnership or LLC | Profit shares and draws reduce equity, with no expense. Fixed payments for services that do not depend on profit are commonly expensed. Follow the agreement and be consistent |

A partnership can look far more profitable than an identical corporation. When comparing to benchmarks, put both on the same basis. Disclose the policy.

Also ask about **payments to retiring owners**: buyouts, deferred pay, and capital that must be repaid at death or departure. They may be liabilities, and some equity interests must be classified as liabilities (ASC 480). Private companies have relief for some of these. Read the agreement.

---

## Analytical Procedures (Review)

| Procedure | Formula | Why |
|-----------|---------|-----|
| Realization | Fees billed / fees at standard rates | Falling rate means write-downs |
| Utilization | Billable hours / available hours | Explains revenue change |
| Revenue proof | Billable hours x average collected rate | Strong test of total revenue |
| Days in receivables and unbilled | (Receivables + unbilled) / revenue x 365 | Old, uncollectible work |
| Payroll per employee | Payroll / average headcount | Missing accruals, reclassified owners |
| Client concentration | Largest client / revenue | Disclosure, going concern |

**Revenue proof example.** Ten staff billed 12,000 hours at a standard rate of $200. Realization was 80% last year, and nothing suggests a change. Expected revenue is 12,000 x $200 x 80% = **$1,920,000**. Recorded revenue is $2,070,000. The $150,000 difference (7.8%) needs an explanation. Good candidates: a success fee, reimbursed costs recorded gross, or January's invoices dated December 31.

No published benchmarks are given here because we found no source to cite. Use the client's own history first.

---

## Inquiries to Add

- [ ] Which fixed-fee jobs are over budget?
- [ ] Any success fees recorded or expected? What is still uncertain?
- [ ] Any fee disputes, refund demands, or malpractice claims, including ones reported to the insurer?
- [ ] Were any December invoices for work done in January, or the reverse?
- [ ] Any owner leaving, joining, or renegotiating?
- [ ] Does the firm hold client money? Who reconciles it?
- [ ] Any loans to owners, or shared costs with their other businesses?

---

## Disclosures to Look For

| Topic | Content |
|-------|---------|
| Revenue | Types of contracts, when recognized, how progress is measured, payment terms |
| Contract balances | Opening and closing receivables, contract assets, and contract liabilities. Nonpublic entities may skip much of the rest |
| Credit losses | Method, and any ASU 2025-05 election |
| Leases | Office space is usually the largest commitment |
| Owners | Related party loans, retirement obligations, compensation policy |
| Concentrations | Major clients |
| Contingencies | Malpractice claims, net of insurance only where offsetting is allowed |

---

## Common Departures

| Departure | Fix |
|-----------|-----|
| Cash-basis numbers labeled GAAP | Convert or relabel |
| Unbilled work omitted, or carried at full standard rates | Record at expected realizable value |
| Retainers recorded as revenue when received | Liability until earned |
| Client trust money in cash with no liability | Show the liability, or exclude and disclose |
| Partner draws expensed | Charge to equity |
| Contingent fee recorded on "a good feeling" | Apply the constraint |

---

## Sample Representations to Add

```
- Unbilled services are stated at amounts we expect to bill and collect.
- We have told you of all fee arrangements that depend on results.
- Funds held for clients total $______, are kept in separate accounts,
  and agree with our records of individual client balances.
- We have told you of all claims, and circumstances that may lead to
  claims, over our professional services.
```

---

**Related:** [Healthcare guide](healthcare-ssars-guide.md) | [Construction guide](construction-ssars-guide.md) | [Related parties](../advanced-topics/related-party-guidance.md) | [Industry guides index](README.md)

*Last Updated: December 2026*

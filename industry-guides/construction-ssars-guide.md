# Construction Industry SSARS Guide

*Educational only, provided "as is." Not professional advice. See the [full disclaimer](../README.md#%EF%B8%8F-important-disclaimer).*

## Overview

Construction companies present unique challenges for SSARS engagements due to long-term contract accounting, percentage-of-completion revenue recognition, job costing, retainage, bonding requirements, and specialized financial statement presentation.

---

## Types of Construction Entities

| Entity Type | Key Characteristics |
|-------------|-------------------|
| **General contractors** | Overall project responsibility, subcontractor management |
| **Specialty subcontractors** | Specific trade expertise (electrical, plumbing, HVAC) |
| **Heavy/civil contractors** | Infrastructure, highways, bridges |
| **Residential builders** | Spec homes, custom homes, developments |
| **Commercial builders** | Office, retail, industrial buildings |
| **Design-build firms** | Combined design and construction |
| **Construction managers** | Fee-based project oversight |
| **Land developers** | Site preparation, infrastructure |

---

## Critical Accounting Considerations

### 1. Revenue Recognition (ASC 606)

Construction contracts are typically accounted for **over time** using an input or output method:

```
┌─────────────────────────────────────────────────────────────┐
│           REVENUE RECOGNITION - OVER TIME                    │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Step 1: Identify contract(s) with customer                 │
│  Step 2: Identify performance obligations                    │
│  Step 3: Determine transaction price                         │
│  Step 4: Allocate price to performance obligations           │
│  Step 5: Recognize revenue as obligations satisfied          │
│                                                              │
│  For Construction: Typically ONE performance obligation      │
│  (integrated output) recognized OVER TIME                    │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

#### Measuring Progress

| Method | Basis | Best Used When |
|--------|-------|---------------|
| **Cost-to-cost** | Costs incurred ÷ Total estimated costs | Most common; costs correlate with progress |
| **Survey of work** | Physical completion % | Observable progress stages |
| **Units delivered** | Output measures | Standard unit production |
| **Milestones** | Discrete stages of completion | Clear milestone points |

#### The Critical Calculation

```
PERCENTAGE OF COMPLETION CALCULATION:

Costs Incurred to Date                    $   750,000
Estimated Costs to Complete               +   250,000
                                          -----------
Total Estimated Costs                     $ 1,000,000

Percent Complete = $750,000 ÷ $1,000,000 = 75%

Contract Price                            $ 1,200,000
× Percent Complete                              × 75%
                                          -----------
Revenue to Recognize (cumulative)         $   900,000
Less: Revenue Previously Recognized           (600,000)
                                          -----------
Current Period Revenue                    $   300,000
```

**Before you trust the percentage:** leave unexpected wasted material and labor out of costs incurred. If large third-party materials were delivered but not yet installed and the conditions in ASC 606-10-55-21(b) are met, take their cost out of the numerator, the denominator *and* the contract price, then add revenue equal to that cost (no margin). Materials the customer does not yet control are inventory.

#### Loss Contracts (ASC 605-35)

When total estimated cost is more than the total contract price, recognize the **whole** expected loss right away. The accrual is only the part not already in income:

```
Provision = Total expected loss - Loss already recognized to date
          = Total expected loss x (1 - percent complete)   [cost-to-cost]

Example: price $1,000,000; total estimated cost $1,100,000; 60% complete
Total expected loss                       $ (100,000)
Loss already recognized (60%)             $  (60,000)
Provision to record now                   $   40,000
```

### 2. Contract Assets and Liabilities

| Account | Definition | Presentation |
|---------|------------|--------------|
| **Contract asset** | Revenue recognized > Billings, net by contract | Usually current (operating cycle) |
| **Contract liability** | Billings > Revenue recognized, net by contract | Usually current (operating cycle) |
| **Retainage - still conditional** | Withheld until further work, completion or acceptance | Part of that contract's *net contract asset or liability*, even though billed |
| **Retainage - unconditional** | Only the passage of time remains | Receivable |
| **Retainage payable** | Amounts withheld from subs | Current or long-term liability |

Each contract is shown net as one contract asset or one contract liability. Do not net one contract against another. See the [FASB staff educational paper on retainage](https://storage.fasb.org/FASB%20Staff%20Educational%20Paper%E2%80%94Topic%20606%E2%80%94Presentation%20and%20Disclosure%20of%20Retainage%20for%20Construction%20Contractors.pdf) (April 2025), which explains existing GAAP and suggests voluntary captions such as "contract assets, including conditional retainage of $X."

### 3. Costs to Obtain/Fulfill Contracts

| Cost Type | Treatment |
|-----------|-----------|
| **Pre-contract costs** | Expense as incurred (unless specific exception) |
| **Bid costs** | Expense as incurred, unless incurred only because the contract was won, or chargeable to the customer win or lose |
| **Mobilization costs** | Capitalize only if all three ASC 340-40-25-5 conditions are met; amortize over contract |
| **Direct costs** | Include in job costs |
| **Indirect costs** | Allocate systematically |

### 4. Change Orders and Claims

| Item | Recognition |
|------|------------|
| **Approved change orders** | Modify the contract price (or treat as a separate contract if the added work is distinct and priced at its stand-alone price) |
| **Unapproved change orders** | If the scope is approved or enforceable but the price is not settled: variable consideration, subject to the constraint |
| **Claims** | Include only if enforceable, and only to the extent it is **probable** that a significant reversal of cumulative revenue will not occur (ASC 606-10-32-11; "highly probable" is the IFRS 15 wording) |
| **Incentive payments** | Variable consideration - estimate and constrain |
| **Penalties and liquidated damages** | Variable consideration - reduce transaction price |

---

## Key Financial Statement Areas

### Balance Sheet Considerations

```
CONSTRUCTION BALANCE SHEET - KEY ACCOUNTS:

ASSETS:
  Cash and equivalents
  Contract receivables
    Billed receivables
    Retainage (unconditional portion only)
    Less: allowance for credit losses
  Contracts in progress (cost + profit to date)
  Less: Billings to date
    = Contract assets (underbillings, including
      conditional retainage)
  Inventory (materials, work in process)
  Property and equipment (heavy equipment)
  Deposits on equipment

LIABILITIES:
  Accounts payable - trade
  Retainage payable
  Contracts in progress (cost + profit to date)
  Less: Billings to date
    = Contract liabilities (overbillings)
  Notes payable - equipment
  Line of credit
  Provision for losses on contracts
  Accrued payroll and taxes
```

### Working Capital Analysis

```
CONSTRUCTION WORKING CAPITAL:

Current Assets (contract assets are ALREADY included)
Less: Current Liabilities (contract liabilities are ALREADY included)
= Working Capital

SURETIES THEN OFTEN SUBTRACT ITEMS THEY DISCOUNT, FOR EXAMPLE:
- Prepaid expenses
- Receivables over 90 days old
- Related party and owner receivables
- Some or all underbillings (especially on nearly finished jobs)
- Slow or obsolete inventory
= Adjusted Working Capital

Do not add underbillings a second time. Each surety has its own
formula; ask for it.
```

---

## Review Engagement Considerations

### Analytical Procedures for Construction

#### Job-Level Analysis

| Procedure | What to Look For |
|-----------|-----------------|
| Gross profit by job | Unusual margins, fade/gain analysis |
| Cost-to-complete analysis | Estimates vs. reality |
| Over/underbilling analysis | Extreme positions, billing practices |
| Job aging | Old jobs, stale costs |
| Backlog analysis | Future revenue, capacity |
| Change order status | Unapproved amounts |

#### Key Ratios

| Ratio | Formula | What It Means |
|-------|---------|--------------|
| **Gross profit margin** | Gross profit ÷ Revenue | Project profitability |
| **Underbillings ratio** | Underbillings ÷ Equity | Financing of WIP |
| **Overbillings ratio** | Overbillings ÷ Revenue | Advance billing practices |
| **Working capital ratio** | Current assets ÷ Current liabilities | Short-term liquidity |
| **Backlog ratio** | Backlog ÷ Annual revenue | Future work |
| **Equipment utilization** | Revenue ÷ Equipment cost | Asset efficiency |
| **Revenue per employee** | Revenue ÷ FTEs | Labor productivity |

#### Trend Analysis

| Procedure | What to Look For |
|-----------|-----------------|
| Revenue trends | Growth, project size changes |
| Margin trends | Competitive pressures, estimating accuracy |
| Over/under billing trends | Billing practices changes |
| G&A as % of revenue | Overhead efficiency |
| Equipment costs | Fleet management |

### Inquiry Areas for Construction

```
Suggested Construction-Specific Inquiries (in addition to those
AR-C 90 requires):

[ ] Status of major contracts - progress, issues, disputes
[ ] Change orders - approved, pending, disputed
[ ] Claims - filed, received, status
[ ] Cost-to-complete estimates - methodology, who prepares
[ ] Significant estimate revisions - jobs with fade/gain
[ ] Bonding capacity and relationships
[ ] Equipment fleet - owned, leased, utilization
[ ] Subcontractor issues - defaults, disputes, retainage
[ ] Warranty obligations and claims
[ ] Joint venture or partnership arrangements
[ ] Bid pipeline and new awards
[ ] Owner disputes or payment issues
[ ] Safety issues, OSHA citations
[ ] Surety company requirements
[ ] Bank/lender covenant compliance
```

---

## Compilation Considerations

### Financial Statement Presentation

#### WIP Schedule (Critical Document)

```
WORK IN PROGRESS SCHEDULE
For the Year Ended December 31, 20XX

                              Contract    Costs      Gross     Revenue    Billings    Over/(Under)
Job #  Job Name               Amount     Incurred   Profit    Earned     to Date     Billed
-----  ---------------------  ---------  ---------  --------  ---------  ----------  -----------
1001   City Hall Renovation   1,500,000    900,000   150,000  1,050,000  1,100,000      50,000
1002   School Addition        2,000,000  1,600,000   200,000  1,800,000  1,700,000    (100,000)
1003   Office Building        3,500,000  2,100,000   350,000  2,450,000  2,300,000    (150,000)
1004   Retail Center          1,000,000    720,000    80,000    800,000    850,000      50,000
       ---------------------- ---------  ---------  --------  ---------  ----------  -----------
       TOTALS                 8,000,000  5,320,000   780,000  6,100,000  5,950,000    (150,000)
                              =========  =========  ========  =========  ==========  ===========

Contract assets (underbillings)                                                         250,000
Contract liabilities (overbillings)                                                    (100,000)
                                                                                      -----------
Net position (reconciles to the total above)                                            150,000
                                                                                      ===========
```

Show the $250,000 and the $100,000 separately on the balance sheet; do not present the $150,000 net. A full schedule also has columns for total estimated cost, percent complete, estimated gross profit, and prior-period and current-period amounts. Billings above the contract price, or margin that differs from the job's estimated margin, are signs of an error.

#### Disclosures

| Disclosure | Content |
|------------|---------|
| **Revenue recognition** | Method for measuring progress |
| **Contract balances** | Assets, liabilities, retainage |
| **Significant judgments** | Estimates, variable consideration |
| **Backlog** | Remaining performance obligations: public companies. **Nonpublic entities may omit this entirely** (ASC 606-10-50-16); many contractors give it voluntarily for sureties |
| **Contract costs** | Capitalized costs, amortization; nonpublic entities may elect out (ASC 340-40-50-4) |
| **Credit losses** | Policy for receivables and contract assets (ASC 326), and any election under ASU 2025-05 (annual periods beginning after December 15, 2025; [ASU text](https://storage.fasb.org/ASU%202025-05.pdf)) |
| **Concentrations** | Major customers, geography, bonding |
| **Related parties** | Common in construction (affiliated companies) |

### Common Departures from GAAP (Construction)

| Departure | Issue |
|-----------|-------|
| **Completed contract method** | Not a method under ASC 606. Revenue at a point in time applies only if none of the over-time criteria in 606-10-25-27 is met. (It may appear in income tax basis statements, a special purpose framework) |
| **No loss provision** | The full expected loss must be recognized once it is evident (ASC 605-35) |
| **Improper cost-to-complete** | Not updating estimates |
| **Ignoring variable consideration** | Not including change orders/claims properly |
| **Missing contract balance disclosures** | Required under ASC 606 |
| **Retainage classification** | Conditional retainage shown as a receivable instead of in the net contract position |

---

## Special Considerations

### Job Cost Systems

Understanding the client's job cost system is critical:

| Element | Considerations |
|---------|---------------|
| **Direct labor** | Tracked to jobs, burden rates |
| **Direct materials** | Purchase orders, inventory tracking |
| **Subcontractor costs** | Contracts, change orders, retainage |
| **Equipment costs** | Owned equipment allocation, rentals |
| **Overhead allocation** | Method, consistency, reasonableness |

### Bonding and Surety

| Aspect | Importance |
|--------|-----------|
| **Bonding capacity** | Limits work that can be taken |
| **Working capital** | Key metric for sureties |
| **WIP schedule accuracy** | Sureties rely heavily on this |
| **Indemnity agreements** | Personal guarantees, collateral |
| **Letter of credit** | Alternative to bonds |

### Joint Ventures

Common in large construction projects:

| Issue | Consideration |
|-------|---------------|
| **Equity method** | For significant joint ventures |
| **Consolidation** | If control exists |
| **Proportionate consolidation** | Allowed only in limited cases, such as unincorporated construction ventures |
| **New JV formed on or after January 1, 2025** | The venture's own statements measure contributed net assets at fair value (ASU 2023-05) |
| **Related party** | Transactions with JV partners |

---

## Issues to Watch For in Peer Review - Construction

These are practice observations, not a published AICPA list or ranking.

| Deficiency | Prevention |
|------------|------------|
| No WIP schedule | Obtain and analyze for all engagements |
| Cost-to-complete not evaluated | Inquire about estimate methodology |
| Change orders not addressed | Determine status and recognition |
| Missing contract asset/liability disclosure | Present properly on face or notes |
| Fade/gain analysis not performed | Compare original to revised estimates |
| Loss provision missing or miscalculated | Test every job where estimated cost exceeds price |
| Retainage not properly presented | Classify or disclose appropriately |

---

## Documentation Checklist - Construction Engagements

### Compilation Documentation

```
[ ] Engagement letter referencing construction considerations
[ ] Understanding of revenue recognition method
[ ] WIP schedule obtained and read
[ ] Job cost system understanding documented
[ ] Change order status determined
[ ] Cost-to-complete methodology understood
[ ] Bonding arrangements noted
[ ] Significant contracts reviewed
[ ] Related party identification (JVs, affiliates)
```

### Review Documentation

```
[ ] All compilation documentation items
[ ] Analytical procedures tailored to construction
[ ] Gross profit by job analysis
[ ] Fade/gain analysis on significant jobs
[ ] Over/underbilling analysis
[ ] Backlog analysis and trends
[ ] Inquiries about job status, disputes, claims
[ ] Working capital analysis
[ ] Representation letter addresses construction items
```

---

## Sample Representation Letter Items - Construction

```
Construction-Specific Representations:

• Revenue has been recognized over time using the [cost-to-cost/other]
  method in accordance with ASC 606.

• Costs to complete on all contracts have been estimated based on
  current information, and such estimates are reasonable and include
  all anticipated costs to complete the contracts.

• All approved and unapproved change orders have been disclosed, and
  variable consideration has been included only to the extent it is
  probable that a significant revenue reversal will not occur.

• Provisions have been recorded for the full expected loss on all
  contracts where estimated total cost exceeds the contract price.

• All known contract disputes, claims, and pending litigation have
  been disclosed.

• The work in progress schedule accurately reflects the status of all
  contracts as of the balance sheet date.

• Contract assets (underbillings) and contract liabilities (overbillings)
  have been properly classified.

• All retainage receivable is expected to be collected within [timeframe],
  and the allowance for credit losses is adequate. Conditional
  retainage is included in contract assets or liabilities.

• All significant joint ventures and construction-related related party
  transactions have been disclosed.

• The company is in compliance with all bonding requirements and there
  are no known issues with surety relationships.

• All warranty obligations have been appropriately accrued.
```

---

## Key Takeaways

1. **The WIP schedule is everything** - Must understand and analyze it
2. **Cost-to-complete is a critical estimate** - Evaluate methodology and reasonableness
3. **Change orders require judgment** - Approved vs. unapproved treatment differs
4. **Over/underbillings tell a story** - Extreme positions indicate issues
5. **Fade analysis is essential** - Compare original to revised estimates
6. **Bonding matters** - Working capital and WIP accuracy are critical
7. **ASC 606 changed construction accounting** - The completed contract method is not available under GAAP

---

## Resources

- AICPA Audit and Accounting Guide: Construction Contractors
- [FASB staff educational paper: retainage for construction contractors](https://storage.fasb.org/FASB%20Staff%20Educational%20Paper%E2%80%94Topic%20606%E2%80%94Presentation%20and%20Disclosure%20of%20Retainage%20for%20Construction%20Contractors.pdf) (April 2025)
- CFMA (Construction Financial Management Association)
- AGC (Associated General Contractors)
- Surety industry publications

---

**Related Guides:**
- [Real Estate SSARS Guide](real-estate-ssars-guide.md) (for developers)

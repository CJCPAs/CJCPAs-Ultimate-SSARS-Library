# Real Estate Industry SSARS Guide

*Educational only, provided "as is." Not professional advice. See the [full disclaimer](../README.md#%EF%B8%8F-important-disclaimer).*

## Overview

Real estate entities present unique challenges for SSARS engagements due to diverse business models, complex revenue recognition timing, property valuation considerations, debt structures, and varied legal entity structures.

---

## Types of Real Estate Entities

| Entity Type | Key Characteristics |
|-------------|-------------------|
| **Property management companies** | Fee-based, trust accounts, tenant relations |
| **Landlords/property owners** | Rental income, depreciation, capital improvements |
| **Real estate developers** | Construction, lot sales, profit recognition timing |
| **REITs** | Distribution requirements; SEC-registered REITs need an audit under PCAOB standards, not a SSARS engagement |
| **Real estate brokers** | Commission income, agency relationships |
| **Homebuilders** | Spec and custom homes, lot development |
| **Commercial property investors** | NNN leases, CAM charges, tenant improvements |
| **Real estate syndications** | Investor reporting, waterfall distributions |
| **Property flippers** | Inventory vs. fixed asset classification |

---

## Critical Accounting Considerations

### 1. Property Classification

```
┌─────────────────────────────────────────────────────────────┐
│              PROPERTY CLASSIFICATION DECISION TREE           │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Is property held for:                                       │
│                                                              │
│  SALE IN ORDINARY COURSE → REAL ESTATE INVENTORY            │
│  • Developers, homebuilders, flippers                        │
│  • In development: cost, tested for impairment (ASC 360)     │
│  • Completed: lower of carrying amount or fair value less    │
│    cost to sell                                              │
│  • No depreciation                                           │
│                                                              │
│  RENTAL INCOME → FIXED ASSETS                               │
│  • Landlords, investors                                      │
│  • Carried at cost less depreciation                         │
│  • Test for impairment                                       │
│                                                              │
│  HELD FOR SALE (ASC 360) → SPECIAL PRESENTATION             │
│  • ALL held-for-sale criteria met (approved plan, actively   │
│    marketed, sale probable, generally within one year)       │
│  • Lower of carrying amount or fair value less cost to sell  │
│  • Cease depreciation                                        │
│  • Report separately                                         │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### 2. Revenue Recognition

#### Rental Revenue

| Component | Recognition |
|-----------|------------|
| **Base rent** | Straight-line over lease term |
| **Percentage rent** | When breakpoint achieved |
| **CAM charges** | As services provided. A lessor may elect to combine CAM with rent as one component if the timing matches and the lease is an operating lease. Costs the tenant pays directly to third parties are left out |
| **Lease termination fees** | If the tenant leaves now, on termination; if the tenant stays for a time, treat as a modification and spread over the remaining term |
| **Tenant improvement allowances** | Lease incentive - reduces rental revenue over the lease term |

**Collectibility:** operating lease receivables are outside ASC 326 (CECL). Under ASC 842-30, if collection of substantially all payments is not probable, limit revenue to cash received.

#### ASC 842 - Lessor Accounting

| Lease Type | Classification Criteria |
|------------|------------------------|
| **Operating lease** | Default - most common for landlords |
| **Sales-type lease** | Any one of five tests: ownership transfers; purchase option reasonably certain; term is the major part of remaining life; present value is substantially all of fair value; asset is specialized |
| **Direct financing lease** | Fails the five tests, but payments *plus a third-party residual guarantee* are substantially all of fair value, and collection is probable |

#### Property Sales (ASC 606 or ASC 610-20)

Use ASC 606 when the buyer is a customer (developer or homebuilder selling lots or homes). Use ASC 610-20 when a landlord or investor sells a rental property: report a net gain or loss, not revenue. Both use the same contract and control tests.

Sale revenue recognized when:
1. Contract exists
2. Control transfers to buyer
3. Typically at closing (in full)

**Key considerations:**
- Seller financing arrangements
- Repurchase options (a seller's right or duty to buy back usually prevents sale accounting)
- Continuing involvement

### 3. Lease Accounting (Tenant/Lessee - ASC 842)

For real estate entities as tenants:

| Element | Treatment |
|---------|-----------|
| **Right-of-use asset** | Present value of lease payments |
| **Lease liability** | Same, separate current/long-term |
| **Lease expense** | Straight-line for operating leases |
| **Initial direct costs** | Add to ROU asset |
| **Lease incentives** | Reduce ROU asset |

### 4. Development and Construction

| Phase | Accounting Treatment |
|-------|---------------------|
| **Pre-acquisition** | Expense until probable acquisition |
| **Land acquisition** | Capitalize all direct costs |
| **Development** | Capitalize interest, taxes, direct costs |
| **Construction** | Capitalize all construction costs |
| **Completion** | Begin depreciation or hold as inventory |

#### Interest Capitalization

```
INTEREST CAPITALIZATION:

Qualifying assets:
• Assets constructed for own use
• Discrete projects developed for sale or lease

Capitalize interest during:
• Active development/construction period
• Until asset is ready for intended use

Stop capitalizing when:
• Asset is substantially complete
• Development activities are intentionally suspended (brief
  interruptions do not stop capitalization)
```

---

## Key Financial Statement Areas

### Balance Sheet Considerations

```
REAL ESTATE BALANCE SHEET - KEY ACCOUNTS:

ASSETS:
  Cash and equivalents
  Tenant receivables
  Prepaid expenses
  Real estate held for investment
    Land
    Buildings
    Improvements
    Less: Accumulated depreciation
  Real estate held for sale
  Real estate under development
  Investment in joint ventures
  Restricted cash - tenant security deposits held

LIABILITIES:
  Accounts payable
  Accrued expenses
  Deferred revenue (prepaid rent)
  Security deposits payable
  Notes payable - mortgage debt
  Line of credit
  Lease liabilities
```

### Income Statement Considerations

```
REAL ESTATE INCOME STATEMENT:

Rental revenues:
  Base rent
  Percentage rent
  CAM recoveries
  Other tenant charges
Total rental revenues

Property operating expenses:
  Property taxes
  Insurance
  Utilities
  Repairs and maintenance
  Property management fees
  Legal and professional
Total property operating expenses

Net operating income (NOI)

Other income (expense):
  Interest income
  Interest expense
  Depreciation
  Gain/loss on property sales
  Impairment charges

Net income
```

---

## Review Engagement Considerations

### Analytical Procedures for Real Estate

#### Property-Level Analysis

| Procedure | What to Look For |
|-----------|-----------------|
| Occupancy rates | Trends, comparison to market |
| Rent per square foot | Market comparison |
| Operating expense ratio | Efficiency trends |
| CAM recovery rate | Recovery of pass-through costs |
| Tenant turnover | Lease stability |

#### Key Ratios

| Ratio | Formula | What It Means |
|-------|---------|--------------|
| **Occupancy rate** | Occupied SF ÷ Total SF | Property utilization |
| **NOI margin** | NOI ÷ Revenue | Operating efficiency |
| **Debt service coverage** | NOI ÷ Debt service | Ability to cover debt |
| **Loan-to-value** | Debt ÷ Property value | Leverage level |
| **Cap rate** | NOI ÷ Property value | Investment return measure |
| **Expense ratio** | Operating expenses ÷ Revenue | Cost management |
| **Breakeven occupancy** | (Operating expenses + Debt service) ÷ Potential gross income | Minimum occupancy needed |

#### Development Project Analysis

| Procedure | What to Look For |
|-----------|-----------------|
| Cost-to-complete | Budget vs. actual |
| Capitalized interest | Proper calculation |
| Pre-sales/pre-leasing | Demand indicators |
| Estimated margins | Developer's projections |
| Financing terms | Interest rates, maturities |

### Inquiry Areas for Real Estate

```
Suggested Real Estate-Specific Inquiries (in addition to those
AR-C 90 requires):

[ ] Occupancy trends and significant tenant changes
[ ] Lease renewals, expirations, defaults
[ ] Rent concessions or abatements granted
[ ] CAM reconciliations and disputes
[ ] Property condition, capital needs
[ ] Environmental issues (Phase I, contamination)
[ ] Property tax assessments and appeals
[ ] Insurance coverage adequacy
[ ] Debt covenant compliance
[ ] Refinancing plans or needs
[ ] Related party transactions (common in RE)
[ ] Property sales completed or planned
[ ] Development project status
[ ] Joint venture activities
[ ] Property impairment indicators
[ ] Subsequent events (sales, casualties)
```

---

## Compilation Considerations

### Financial Statement Presentation

#### Required Disclosures

| Disclosure | Content |
|------------|---------|
| **Property description** | Type, location, size |
| **Depreciation** | Methods, lives |
| **Lease information** | Terms, future minimums |
| **Related parties** | Very common in real estate |
| **Debt** | Terms, maturities, covenants |
| **Commitments** | Development, capital calls |
| **Impairment** | Indicators and assessment |

### Common Departures from GAAP (Real Estate)

| Departure | Issue |
|-----------|-------|
| **Cash basis rent revenue** | Should be straight-line for operating leases. (Income tax basis statements are a common alternative, but must be labeled as a special purpose framework) |
| **No depreciation** | Required for investment property |
| **Improper interest capitalization** | During development |
| **Missing lease disclosures** | Both lessor and lessee |
| **Related party not disclosed** | Very common omission |
| **Impairment not considered** | Required when indicators exist |
| **Improper development costs** | Should capitalize during active development |

---

## Special Considerations

### Related Party Transactions

Real estate commonly involves related party transactions:

| Common Situations | Disclosure Requirement |
|------------------|----------------------|
| Property management by owner/affiliate | Disclose terms and amounts |
| Leases to related entities | Disclose terms |
| Loans from/to related parties | Disclose terms and balances |
| Development services by affiliate | Disclose relationship and amounts |
| Property transfers between entities under common control | Usually recorded at the transferor's carrying amount, not fair value; difference goes to equity |
| Leases between entities under common control | ASU 2023-01: private companies may elect to use the written terms; improvements are amortized over their useful life to the common control group |
| Possible variable interest entities | A private company may elect not to apply VIE guidance to common control entities if it meets the ASU 2018-17 criteria (all or nothing) |

### Property Valuation/Impairment

#### Impairment Indicators

```
IMPAIRMENT INDICATORS - REAL ESTATE:

[ ] Significant decline in market value
[ ] Adverse changes in legal factors (zoning, taxes)
[ ] Significant cost overruns during development
[ ] Major tenant bankruptcy or default
[ ] Significant decline in occupancy
[ ] Significant decline in market rents
[ ] Inability to lease vacant space
[ ] Cash flow losses, negative NOI
[ ] Debt exceeds fair value
[ ] Physical damage or obsolescence
```

#### Impairment Testing (ASC 360)

```
TWO-STEP IMPAIRMENT TEST:

Step 1: Recoverability Test
  Expected undiscounted cash flows > Carrying amount?
  If YES → No impairment
  If NO → Proceed to Step 2

Step 2: Measurement
  Impairment loss = Carrying amount - Fair value
  Write down to fair value
```

### Like-Kind Exchanges (1031)

While primarily a tax concept, understand:
- Since 2018, only real property qualifies ([IRC 1031](https://www.law.cornell.edu/uscode/text/26/1031))
- Deferral is for tax only. For GAAP, gain or loss is generally recognized under ASC 610-20, so book and tax basis differ (and a taxable entity has deferred tax)
- Property identification rules
- Qualified intermediary requirements

---

## Issues to Watch For in Peer Review - Real Estate

These are practice observations, not a published AICPA list or ranking.

| Deficiency | Prevention |
|------------|------------|
| Rental revenue not straight-lined | Apply ASC 842 lessor guidance |
| Related party transactions not disclosed | Inquire specifically about all relationships |
| Missing lease disclosures | Include lessor and lessee disclosures |
| Impairment indicators ignored | Confirm management considered indicators each period |
| Interest capitalization errors | Calculate properly during development |
| Debt disclosures incomplete | Include terms, maturities, covenants |
| Property classification errors | Determine intent and use |

---

## Documentation Checklist - Real Estate Engagements

### Compilation Documentation

```
[ ] Engagement letter referencing real estate considerations
[ ] Understanding of property portfolio
[ ] Revenue recognition methodology documented
[ ] Lease terms for significant tenants
[ ] Related party identification
[ ] Debt terms and covenant compliance
[ ] Development project status (if applicable)
[ ] Known impairment indicators noted and raised with management
[ ] Property classification considered
```

### Review Documentation

```
[ ] All compilation documentation items
[ ] Analytical procedures tailored to real estate
[ ] Occupancy analysis
[ ] Rent roll review
[ ] NOI analysis by property
[ ] Debt service coverage analysis
[ ] Inquiries about tenant issues, property condition
[ ] Development cost analysis (if applicable)
[ ] Representation letter addresses real estate items
```

---

## Sample Representation Letter Items - Real Estate

```
Real Estate-Specific Representations:

• Rental revenue has been recognized on a straight-line basis over
  the lease terms in accordance with GAAP.

• All significant lease agreements have been disclosed, including
  terms, future minimum rents, and tenant improvement obligations.

• Properties have been properly classified as held for investment,
  held for sale, or inventory based on management's intent.

• We have evaluated properties for impairment indicators and believe
  no impairment exists, or appropriate impairment charges have been
  recorded.

• All related party transactions have been disclosed, including
  management agreements, leases, and loans with affiliated parties.

• Interest has been properly capitalized during property development
  activities and ceased upon substantial completion.

• All debt covenants have been complied with, or violations have
  been disclosed and appropriately addressed.

• There are no known environmental liabilities related to our
  properties, or such liabilities have been properly disclosed.

• All property held for sale meets the criteria for such classification
  under ASC 360, and depreciation has been appropriately suspended.
```

---

## Key Takeaways

1. **Property classification is critical** - Inventory vs. fixed asset vs. held for sale
2. **Straight-line rent is required** - Not cash basis for operating leases
3. **Related party transactions are everywhere** - Inquire and disclose
4. **Impairment must be considered** - Evaluate indicators each period
5. **ASC 842 affects both lessor and lessee** - In effect for private companies since fiscal years beginning after December 15, 2021
6. **Interest capitalization during development** - Know when to start/stop
7. **Disclosure requirements are extensive** - Properties, leases, debt, related parties

---

## Resources

- ASC 610-20 - Gains and Losses from the Derecognition of Nonfinancial Assets
- ASC 360 - Property, Plant, and Equipment
- ASC 842 - Leases
- ASC 970 - Real Estate (specific guidance)
- NAREIT (National Association of Real Estate Investment Trusts)
- CCIM Institute

---

**Related Guides:**
- [Construction SSARS Guide](construction-ssars-guide.md) (for developers)
- [Nonprofit SSARS Guide](nonprofit-ssars-guide.md) (for nonprofit property owners)

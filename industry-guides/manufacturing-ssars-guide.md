# Manufacturing Industry SSARS Guide

*Educational only, provided "as is." Not professional advice. See the [full disclaimer](../README.md#%EF%B8%8F-important-disclaimer).*

## Overview

In manufacturing, inventory drives everything. An error in ending inventory is an error in income, dollar for dollar before tax. It also reverses next year, so it damages two years. Most of your attention belongs there.

---

## Types of Entities

| Entity | Watch for |
|--------|-----------|
| **Job shops and fabricators** | Job cost, custom work that may be recognized over time |
| **Process manufacturers** | Units in process, yield, by-products |
| **Assemblers** | Component obsolescence, engineering changes |
| **Contract manufacturers** | Customer-owned materials and tooling |
| **Food producers** | Expiration, recalls, retailer deductions |

---

## Critical Accounting Areas

### 1. What Belongs in Inventory Cost (ASC 330)

| Include | Expense as incurred |
|---------|---------------------|
| Materials, inbound freight, duties | Selling costs, outbound freight |
| Direct labor and related payroll costs | General administration not related to production |
| Variable factory overhead, by actual use | **Abnormal** scrap, rehandling, and freight |
| Fixed factory overhead, at **normal capacity** | Fixed overhead not absorbed because output was abnormally low |
| | Research and development |

**The two errors you will see most:** no overhead in inventory at all, and too much overhead in a slow year.

#### Worked example: a slow year

A plant has fixed overhead of $600,000. Normal production is 60,000 machine hours. This year a customer left and it ran 45,000. Ending inventory contains 6,000 machine hours.

| | Correct | Client's method |
|---|---:|---:|
| Rate | $600,000 / 60,000 = $10.00 | $600,000 / 45,000 = $13.33 |
| Overhead in ending inventory (6,000 hours) | $60,000 | $80,000 |
| Overhead absorbed in production | 45,000 x $10 = $450,000 | $600,000 |
| Expensed directly (idle capacity) | $150,000 | $0 |

Inventory and pre-tax income are **overstated by $20,000**. The client's spreadsheet makes a bad year look better *because* it was a bad year. Ask, "Is your overhead rate based on this year's actual hours or on normal hours?"

### 2. Lower of Cost and Net Realizable Value

| Cost method | Compare cost with |
|-------------|-------------------|
| FIFO, average cost | **Net realizable value**: expected selling price less costs to complete, sell, and ship |
| LIFO, retail inventory method | **Market**: replacement cost, capped at net realizable value and not below net realizable value less a normal profit |

Source: [ASU 2015-11](https://storage.fasb.org/ASU%202015-11.pdf). A write-down sets a new cost. It is not reversed if prices recover later in a following year.

**Example.** 400 units of a slow model cost $310 each. They will sell for $290, need $15 of finishing, and carry a $10 commission. Net realizable value is $290 - $15 - $10 = $265. Write down $45 a unit, or **$18,000**.

Work in process and parts made for that model need the same test. Nobody will buy them separately.

### 3. Standard Costs

Standards are fine if they come close to actual cost. Ask when they were last updated. If variances are significant and relate to goods still on hand, part of them belongs in inventory.

**Example.** Unfavorable material price variances were $60,000 for the year. About 20% of the materials bought are still in ending inventory. $60,000 x 20% = **$12,000** should be added to inventory instead of expensed. Unfavorable variances caused by *waste* are expensed.

### 4. LIFO

LIFO clients need a real computation each year. Review clients should be able to show the layers and the reserve. The IRS **conformity rule** limits showing income on a non-LIFO basis in the primary statements of a taxpayer that uses LIFO for tax. Check with the tax preparer before you change a presentation.

### 5. Revenue

- **Standard goods:** usually at a point in time, when control passes. Read the shipping terms. Goods in transit "FOB destination" on December 31 are still the seller's inventory.
- **Custom goods:** may be **over time** if the item has no alternative use *and* the contract gives an enforceable right to payment for work to date, with a reasonable profit. If so, there is no finished goods inventory for that job. There is revenue and a contract asset. Both conditions are needed. Clients often miss this.
- **Bill-and-hold:** revenue before shipment only if there is a substantive reason, the goods are identified as the customer's and ready to ship, and the seller cannot use them or send them to someone else.
- **Volume rebates and retailer deductions:** reduce revenue as sales are made, not when claimed.
- **Warranties:** a promise that the product works as agreed is an accrued cost. Extra coverage or a separately sold warranty is deferred revenue.

### 6. Other Areas

| Area | Ask |
|------|-----|
| Customer-owned tooling and materials | Are they excluded from inventory and tagged? |
| Consigned goods | What does the client own that is not here? What is here that it does not own? |
| Tooling, dies, spare parts | Capitalize and depreciate, or expense? Is it consistent? |
| Impairment | Are any lines or plants idle? That is a trigger to test long-lived assets |
| Supplier finance programs | If the client uses one to pay vendors, disclosures apply ([ASU 2022-04](https://storage.fasb.org/ASU%202022-04.pdf)) |
| Environmental cleanup | Any notices, spills, or underground tanks? |
| Tariffs | Are duties in inventory cost? Any refund claims recorded? |

---

## Inventory in a Review

You are not required to attend the count. You must still get enough evidence if inventory is material. A set of procedures that usually works:

1. Ask how, when, and by whom the count was done, and how it was reconciled to the ledger
2. Compare quantities of the largest items with last year and with sales since
3. Recompute the extension of several large lines (quantity x cost), and look for unit errors such as each vs. dozen
4. Compare units on hand with the last twelve months of usage. Anything over a year's supply needs a net realizable value question
5. Analyze margin by product line and by month
6. Check cutoff: last receiving and shipping documents before year end
7. Tie the summary to the general ledger

If there are no records and these do not fill the gap, see [scope limitation](../templates/reports/review-scope-limitation.md).

---

## Analytical Procedures

| Procedure | What an odd result suggests |
|-----------|----------------------------|
| Gross margin by product line | Costing error, theft, unrecorded price cuts |
| Days in inventory by class (raw, in process, finished) | Obsolescence, missing cutoff, over-applied overhead |
| Material used / units produced | Scrap, theft, wrong bills of material |
| Overhead absorbed vs. incurred | Slow-year error above |
| Labor / units or machine hours | Productivity or misposting |
| Sales / shipments (weight or units) | Early or late revenue |
| Utilities / machine hours | Independent check on volume |

**Example.** Sales fell 6%, and purchases fell 5%. Inventory rose 22%, and gross margin rose from 28% to 33%. In a slowing plant, margin seldom improves. The likely suspects are overhead rates, a count error, and stock that should have been written down. All three overstate inventory.

---

## Inquiries to Add

- [ ] What was discontinued, redesigned, or returned this year?
- [ ] What was the plant's output compared with a normal year?
- [ ] When were standard costs and overhead rates last changed?
- [ ] What is at outside processors, in transit, or on consignment?
- [ ] Which customers have rebates, chargebacks, or price protection?
- [ ] Any recalls, large warranty claims, or environmental notices?
- [ ] Any purchase commitments above current market price? A loss on a firm, noncancelable commitment is recorded now, not at delivery

---

## Disclosures to Look For

| Topic | Content |
|-------|---------|
| Inventories | Cost method, basis (net realizable value or market), major classes; LIFO reserve if applicable |
| Write-downs | Substantial and unusual losses |
| Revenue | Point in time or over time; returns, rebates, and warranties |
| Warranties | Policy and a rollforward of the accrued liability |
| Concentrations | Customers, suppliers, labor agreements |
| Commitments | Purchase commitments, supplier finance |

---

## Common Departures

| Departure | Typical effect |
|-----------|----------------|
| Inventory at materials cost only | Inventory and equity understated; income wrong by the *change* each year |
| Inventory never counted, or "estimated" | Unknown. In a review, this is an evidence problem |
| No write-down for dead stock | Inventory and income overstated |
| Shop supplies and tools expensed though large | Assets understated |
| Goods in transit or at processors missed | Inventory and payables misstated |

---

## Sample Representations to Add

```
- Inventory quantities were determined by physical count on [date] and
  adjusted to year end.
- Inventories exclude items held for others and items billed to
  customers, and include all items we own at other locations.
- Excess, obsolete, and slow-moving items have been reduced to net
  realizable value.
- Fixed production overhead is allocated using normal capacity.
- We have no losses on purchase commitments, other than as recorded.
```

---

**Related:** [Complete review example (a cabinet maker)](../case-studies/complete-review-example.md) | [Retail guide](retail-ssars-guide.md) | [Construction guide](construction-ssars-guide.md) | [Industry guides index](README.md)

*Last Updated: December 2026*

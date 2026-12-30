# Retail Industry SSARS Guide

*Educational only, provided "as is." Not professional advice. See the [full disclaimer](../README.md#%EF%B8%8F-important-disclaimer).*

## Overview

Retailers have many small sales, thin margins, and large inventories. The main questions are whether inventory is really there and worth what it cost, and whether sales are recorded gross, net, and in the right month.

---

## Types of Entities

| Entity | Watch for |
|--------|-----------|
| **Independent stores** | Cash sales, owner withdrawals, inventory estimated by margin |
| **Multi-location chains** | Transfers in transit, store-level margin, lease terms |
| **E-commerce sellers** | Marketplace net deposits, returns, stock at third-party warehouses |
| **Grocery and convenience** | Spoilage, vendor allowances, fuel and lottery (often agent sales) |
| **Consignment and resale** | Goods the store does not own |
| **Auto and equipment dealers** | Floor plan debt, trade-ins, finance commissions |

---

## Critical Accounting Areas

### 1. Inventory

| Method | Fits | Measured at |
|--------|------|-------------|
| Item cost (FIFO, average) from the point-of-sale system | Most small retailers | Lower of cost and net realizable value |
| Retail inventory method | Stores with many items and stable markups | Lower of cost or market |
| "Last year's margin" with no count | No one, at year end | Not a cost method. Useful only as an analytic |

#### Worked example: the retail inventory method

This is the conventional version. Markdowns are left out of the cost ratio, which approximates lower of cost or market.

| | Cost | Retail |
|---|---:|---:|
| Beginning inventory | $200,000 | $350,000 |
| Purchases | 800,000 | 1,400,000 |
| Freight-in | 20,000 | |
| Net markups | | 50,000 |
| **Goods available, for the ratio** | **$1,020,000** | **$1,800,000** |
| Cost-to-retail ratio: 1,020,000 / 1,800,000 | | **56.67%** |
| Net markdowns | | (100,000) |
| Sales | | (1,450,000) |
| Estimated shrink (1% of sales) | | (14,500) |
| **Ending inventory at retail** | | **$235,500** |
| **Ending inventory at cost** (x 56.67%) | **$133,450** | |
| Cost of goods sold | $886,550 | |

**The common mistake** is to subtract markdowns *before* computing the ratio: 1,020,000 / 1,700,000 = 60.0%. Inventory would then be $141,300, which is **$7,850 too high** under the conventional method.

#### Shrink

Shrink is the gap between the books and the count. If the count was in October, the client must estimate shrink from October to December. A book-to-physical difference of 0% every year does not mean perfect control. It usually means nobody compared them.

#### Obsolescence

Ask for a list of items with no sales in 180 days. Seasonal goods left on December 31 are a clear case. Test them against January clearance prices.

### 2. Revenue

| Item | Treatment |
|------|-----------|
| **Sales tax collected** | Usually a liability, not revenue. An entity may elect to exclude taxes collected from customers, and most do |
| **Returns** | Record expected returns: reduce sales, set up a **refund liability**, and an **asset** for goods coming back |
| **Gift cards** | Liability until used. See below |
| **Loyalty points** | Part of each sale is deferred if points give a customer a material right |
| **Layaway** | Deposit is a liability until control passes, usually at pickup |
| **Consignment, lottery, prepaid phone cards** | Commission only, if the store is an agent |
| **Marketplace sales (as seller)** | Gross sales, with marketplace fees shown as expense, if the seller controls the goods before sale |
| **Vendor allowances** | Generally reduce inventory cost, and so cost of goods sold. Not revenue |
| **Shipping charged to customers** | Revenue. The firm may elect to treat shipping after control passes as a fulfillment cost |

#### Worked example: returns

December sales are $500,000. History shows 6% come back in January. Goods cost 60% of price, and handling a return costs $1,000 in total.

```
Dr Sales (or sales returns)         30,000
   Cr Refund liability                      30,000
Dr Right to recover goods           17,000
   Cr Cost of goods sold                    17,000
```

$30,000 x 60% = $18,000, less $1,000 of expected cost to recover the goods. The net effect on pre-tax income is a **$13,000** decrease. The two balances are shown separately, not netted.

#### Worked example: gift cards

The store sold $100,000 of cards this year. Past data supports 8% never being used. State law does not require turning over unused balances. Customers used $46,000.

| | |
|---|---:|
| Expected to be redeemed: $100,000 x 92% | $92,000 |
| Redeemed so far: 46,000 / 92,000 | 50% |
| Breakage revenue: $8,000 x 50% | $4,000 |
| **Liability: $100,000 - $46,000 - $4,000** | **$50,000** |

If the store cannot support an estimate, it waits until use is **remote**. Any balance owed to a state as unclaimed property stays a liability and never becomes revenue ([Deloitte Roadmap, 8.8](https://dart.deloitte.com/USDART/home/codification/revenue/asc606-10/roadmap-revenue-recognition/chapter-8-step-5-determine-when/8-8-customers-unexercised-rights-breakage)). State laws vary widely.

### 3. Leases

Most retailers rent. Under ASC 842:

- Operating leases go on the balance sheet as a right-of-use asset and a liability
- Rent based on a **percentage of sales** is variable cost, expensed as incurred, and not in the liability
- Options are included in the term if the store is reasonably certain to use them. Large buildouts are evidence that it is
- Landlord allowances reduce the right-of-use asset
- Store closings: consider impairment and remaining obligations

### 4. Cash and Card Settlement

Agree sales to three sources: the point-of-sale report, the processor's report, and the bank. [Technology Considerations](../advanced-topics/technology-guidance.md#cloud-accounting-and-bank-feeds) has a worked entry for net deposits. Card receivables at year end are normally a few days of sales. More than that suggests a posting error or withheld funds.

### 5. Floor Plan and Inventory Loans

Compare the lender's list of units with the client's list. A unit sold but still on the loan ("sold out of trust") is a serious breach and may be fraud. Floor plan debt is usually current.

---

## Analytical Procedures (Review)

| Procedure | Formula | What to look for |
|-----------|---------|------------------|
| Gross margin by department | Gross profit / sales | Shrink, markdowns, costing |
| Inventory turnover | Cost of goods sold / average inventory | Falling turns means old stock |
| Same-store sales | Stores open both full years only | Growth hidden by new stores |
| Sales per square foot | Sales / selling area | Compare the client's own stores |
| Sales tax proof | Sales tax remitted / tax rate | Unrecorded or misposted sales |
| Payroll / sales | By store | Ghost employees, misposting |
| Average ticket x transactions | From the register system | Independent test of revenue |

**Sales tax proof example.** The state returns show $109,600 of tax at 8%. Taxable sales are $109,600 / 0.08 = $1,370,000. The register system shows $60,000 of exempt sales. Expected sales are **$1,430,000**, against $1,450,000 recorded. The $20,000 difference is 1.4%. If your threshold is $25,000, no more work is needed. If it is $10,000, ask.

No published benchmarks are given here because we found no source to cite. Start with the client's own history.

---

## Inquiries to Add

- [ ] When was the last full count, who did it, and what was the difference?
- [ ] What is at warehouses, marketplaces' fulfillment centers, or in transit?
- [ ] What is being cleared out in January?
- [ ] How are gift cards and store credits tracked? What is the state's unclaimed property rule?
- [ ] Any stores closing, or leases in dispute?
- [ ] Do owners take cash or goods? How is it recorded?
- [ ] Any vendor allowances with conditions still to meet?
- [ ] Any card data breach or processor holdback?
- [ ] Is sales tax being collected in every state where it is due?

---

## Common Departures

| Departure | Fix |
|-----------|-----|
| Inventory adjusted to a target margin | Count it, or explain and support the estimate |
| Marketplace deposits recorded as sales | Gross up for fees, refunds, and tax |
| Gift card sales in revenue | Move the unused balance to a liability |
| No return reserve for holiday sales | Record both the liability and the asset |
| Sales tax in revenue | Reclassify |
| Leases not recorded | Record under ASC 842, or consider a special purpose framework |
| Goods taken by the owner left in cost of goods sold | Charge to distributions or compensation |

---

## Disclosures to Look For

Inventory method and basis; revenue policy covering returns, gift cards, and loyalty; opening and closing contract liabilities; leases, including variable cost; advertising expense; debt, including floor plan terms; related party leases; and concentrations in vendors.

---

## Sample Representations to Add

```
- Inventories were counted on [date]. Shrink from that date to year end
  has been estimated using our experience.
- Gift card and store credit liabilities include all unused balances,
  less breakage recognized under our policy. Amounts that may be owed to
  states as unclaimed property are recorded as liabilities.
- Goods held on consignment for others are excluded from inventory.
- Withdrawals of cash or goods by owners have been recorded.
- Sales tax collected has been recorded as a liability and remitted.
```

---

**Related:** [Restaurant guide](restaurant-ssars-guide.md) | [Manufacturing guide](manufacturing-ssars-guide.md) | [Analytical procedures checklist](../checklists/analytical-procedures.md) | [Industry guides index](README.md)

*Last Updated: December 2026*

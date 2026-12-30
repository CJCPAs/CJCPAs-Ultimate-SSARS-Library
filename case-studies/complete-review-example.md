# Complete Review Example: Planning to Report

*Educational only, provided "as is." Not professional advice. See the [full disclaimer](../README.md#%EF%B8%8F-important-disclaimer).*

This page follows one small review from start to finish so you can see how the pieces connect: materiality, analytics, misstatements, the representation letter, the notes, and the report. The company, people, and numbers are fictional. The standards behind each step are in [AR-C 90](../sections/AR-C-90-Review-Engagements.md).

The note disclosures are a teaching example, not a GAAP disclosure checklist. The report and letter wording are educational, not AICPA text.

---

## The Client

**Cedar Ridge Cabinets, Inc.** builds kitchen cabinets for remodelers and small builders. It is a C corporation with one shareholder, Dana Reyes. The bank requires reviewed annual statements. The statements cover the year ended December 31, 2026, one year only.

- The firm is independent. It also drafts the statements and proposes entries. The controller has the skills to oversee that work, approves each entry, and signed the written understanding (ET 1.295).
- The engagement letter was signed by the firm and Ms. Reyes on December 7, 2026.
- Tax is computed at an assumed 25% combined federal and state rate. Book and tax differences are assumed to be zero.
- This is a calendar-2026 engagement, so [SSARS 26](../sections/SSARS-26-Quality-Management.md) applies.

---

## Step 1: Materiality

| | Planning (draft numbers) | Final (after corrections) |
|---|---:|---:|
| Pre-tax income | $376,000 | $281,000 |
| 5% (a practice convention, not a SSARS rule) | $18,800 | $14,050 |
| **Materiality for the statements as a whole** | **$18,000** | **$14,000** |
| Threshold for investigating differences (75%) | $13,500 | $10,500 |
| Clearly trivial (5%) | $900 | $700 |

Pre-tax income is stable and is what the bank watches, so it is the benchmark. The corrections found in Steps 2 and 3 cut pre-tax income by $95,000. AR-C 90 requires you to revise materiality when new information would have led you to a different amount, so it was lowered. The team then rechecked every difference it had accepted under the old threshold. None fell between $10,500 and $13,500, so no more work was needed.

---

## Step 2: Analytical Procedures

### Expectations come first

| Item | How the expectation was built | Expected | Draft | Difference | Investigate? |
|------|-------------------------------|---:|---:|---:|---|
| Cost of goods sold | 70% of sales, the 2025 rate, on draft sales with the 1% price increase of July 1 removed | $3,523,000 | $3,480,000 | $(43,000) | **Yes** |
| Year-end inventory | 2025 inventory-to-cost ratio (510 / 3,220) x draft cost | $551,000 | $580,000 | $29,000 | **Yes** |
| Selling and administrative | 2025 amount of $1,100,000 + 4% wage and cost growth + one new salesperson at $30,000 | $1,174,000 | $1,180,000 | $6,000 | No |
| Depreciation | 2025 amount of $100,000 + half a year on $150,000 of 10-year equipment bought July 1 | $107,500 | $110,000 | $2,500 | No |
| Interest expense | Average debt of $360,000 x 6.5% | $23,400 | $24,000 | $600 | No |

(The first two expectations are rounded to the nearest thousand.)

### Sales by quarter (disaggregated revenue)

| Quarter | 2026 draft | 2025 | Growth |
|---------|---:|---:|---:|
| Q1 | $1,150,000 | $1,060,000 | 8.5% |
| Q2 | 1,230,000 | 1,130,000 | 8.8% |
| Q3 | 1,290,000 | 1,190,000 | 8.4% |
| **Q4** | **1,390,000** | **1,220,000** | **13.9%** |
| Year | $5,060,000 | $4,600,000 | 10.0% |

Three quarters grew about 8.5%. The fourth grew 13.9%, and gross margin rose from 30.0% to 31.2% in the same draft. High sales with a high margin at year end suggests sales recorded too early.

### Follow-up

**Sales cutoff.** *Inquiry:* "Which December invoices shipped after year end?" The controller found one: a $60,000 order invoiced December 30 and shipped January 4. The cabinets were still on the floor and were counted in inventory. So sales and receivables were too high, but cost of goods sold was already right.

After removing it, fourth-quarter growth is 9.0%. Expected cost of goods sold on corrected sales is $3,482,000, against $3,480,000 recorded. The $2,000 difference needs no further work.

**Inventory.** *Inquiry:* "Is there anything you have stopped selling?" A cabinet line was dropped in October. The stock cost $50,000. The company expects to sell it for $16,000, with $1,000 of selling costs. Net realizable value is $15,000, so a $35,000 write-down is needed (ASC 330-10-35-1B: inventory measured at FIFO or average cost is carried at the lower of cost and net realizable value).

> **What makes this good documentation:** the expectation, its source, the acceptable difference, the question asked, the answer, and what was done about it are all in the file. "Margin up, per client due to pricing" would not be enough.

---

## Step 3: Misstatements

### Corrected (management approved and posted)

| # | Entry | Debit | Credit |
|---|-------|---:|---:|
| 1 | Sales | $60,000 | |
| | Accounts receivable | | $60,000 |
| 2 | Cost of goods sold | 35,000 | |
| | Inventories | | 35,000 |
| 3 | Income tax payable (25% x $95,000) | 23,750 | |
| | Income tax expense | | 23,750 |

Entry 3 assumes the write-down is deductible this year. Tax rules for write-downs are stricter than GAAP, so check before you book it.

### Uncorrected

| Item | Type | Pre-tax effect | Tax effect | Net income effect |
|------|------|---:|---:|---:|
| December freight bill not accrued | Factual | $6,000 overstated | $(1,500) | $4,500 overstated |

$6,000 is below materiality of $14,000. It does not change a trend, affect a covenant, or involve a related party. Management asked not to post it. It goes on the schedule attached to the representation letter.

---

## Step 4: From Draft to Final

| | Draft | Corrections | Final |
|---|---:|---:|---:|
| Net sales | $5,060,000 | $(60,000) | $5,000,000 |
| Cost of goods sold | 3,480,000 | 35,000 | 3,515,000 |
| Gross profit | 1,580,000 | (95,000) | 1,485,000 |
| Selling and administrative | 1,180,000 | | 1,180,000 |
| Interest expense | 24,000 | | 24,000 |
| Income before taxes | 376,000 | (95,000) | 281,000 |
| Income tax expense | 94,000 | (23,750) | 70,250 |
| **Net income** | **$282,000** | **$(71,250)** | **$210,750** |

Two questions from a review with no testing of transactions cut reported income by a quarter.

---

## Step 5: The Financial Statements

### Balance Sheet, December 31, 2026

| Assets | |
|---|---:|
| Cash | $89,000 |
| Accounts receivable, net of allowance for credit losses of $12,000 | 488,000 |
| Inventories | 545,000 |
| Prepaid expenses | 34,000 |
| **Total current assets** | **1,156,000** |
| Property and equipment, net | 600,000 |
| Operating lease right-of-use asset | 229,353 |
| **Total assets** | **$1,985,353** |

| Liabilities and Stockholder's Equity | |
|---|---:|
| Accounts payable | $262,000 |
| Accrued expenses | 98,000 |
| Income taxes payable | 15,250 |
| Current portion of long-term debt | 80,000 |
| Current portion of operating lease liability | 73,473 |
| **Total current liabilities** | **528,723** |
| Long-term debt, less current portion | 240,000 |
| Operating lease liability, less current portion | 155,880 |
| **Total liabilities** | **924,603** |
| Common stock | 100,000 |
| Retained earnings | 960,750 |
| **Total stockholder's equity** | **1,060,750** |
| **Total liabilities and stockholder's equity** | **$1,985,353** |

### Statement of Income and Retained Earnings, Year Ended December 31, 2026

| | |
|---|---:|
| Net sales | $5,000,000 |
| Cost of goods sold | 3,515,000 |
| Gross profit | 1,485,000 |
| Selling and administrative expenses | 1,180,000 |
| Operating income | 305,000 |
| Interest expense | 24,000 |
| Income before income taxes | 281,000 |
| Income tax expense | 70,250 |
| **Net income** | **210,750** |
| Retained earnings, beginning of year | 850,000 |
| Dividends | (100,000) |
| **Retained earnings, end of year** | **$960,750** |

### Statement of Cash Flows, Year Ended December 31, 2026

| | |
|---|---:|
| **Operating activities** | |
| Net income | $210,750 |
| Depreciation | 110,000 |
| Provision for credit losses | 2,000 |
| Write-down of inventories | 35,000 |
| Accounts receivable | (70,000) |
| Inventories | (70,000) |
| Prepaid expenses | (4,000) |
| Accounts payable | 22,000 |
| Accrued expenses | 8,000 |
| Income taxes payable | (4,750) |
| **Net cash provided by operating activities** | **239,000** |
| **Investing:** purchase of equipment | **(150,000)** |
| **Financing:** principal payments on long-term debt | (80,000) |
| Dividends paid | (100,000) |
| **Net cash used in financing activities** | **(180,000)** |
| **Net decrease in cash** | **(91,000)** |
| Cash, beginning of year | 180,000 |
| **Cash, end of year** | **$89,000** |

**Ties to check in every file:** assets equal liabilities plus equity; ending retained earnings agrees between statements; ending cash agrees to the balance sheet; every note total agrees to its line.

---

## Step 6: Selected Notes

Only the notes that teach something are shown.

> **1. Nature of business and significant accounting policies.** The Company manufactures cabinets for remodelers and builders in one state. *Revenue* is recognized at the point in time when cabinets ship and control passes to the customer. Payment is due in 30 days. *Receivables* arise from sales to customers. Gross receivables were $500,000 at December 31, 2026, and $430,000 at December 31, 2025. The Company elected the practical expedient to assume that conditions at the balance sheet date do not change over the remaining life of current receivables. *Inventories* are stated at the lower of cost (first-in, first-out) and net realizable value. *Property and equipment* is depreciated straight-line over 5 to 10 years. *Estimates* are used in preparing the statements, and actual results could differ.
>
> **2. Inventories.** Raw materials $240,000; work in process $95,000; finished goods $210,000; total $545,000. The Company wrote down a discontinued cabinet line by $35,000 in 2026. The charge is in cost of goods sold.
>
> **3. Property and equipment.** Machinery and equipment $1,130,000; vehicles $220,000; total cost $1,350,000; less accumulated depreciation $750,000; net $600,000. Depreciation expense was $110,000.
>
> **4. Long-term debt.** Bank term loan at 6.5%, due in annual principal payments of $80,000 through 2030, secured by substantially all assets and personally guaranteed by the shareholder. Balance $320,000. Maturities: $80,000 in each of 2027, 2028, 2029, and 2030. Interest paid was $24,000.
>
> **5. Operating lease with related party.** The Company leases its shop from Reyes Properties, LLC, which is owned by the Company's shareholder. The lease runs through December 31, 2029, with payments of $82,647 due each December 31. Lease cost and cash paid in 2026 were both $82,647. The remaining term is 3 years, and the discount rate is 4.0%, the risk-free rate, which the Company elected for real estate. Future payments of $82,647 in each of 2027, 2028, and 2029 total $247,941, less interest of $18,588, for a liability of $229,353.
>
> **6. Income taxes.** Expense is all current: federal $56,022 and state $14,228. The effective rate differs from the 21% federal rate mainly because of state taxes. Income taxes paid in 2026 were $75,000: federal $60,000 and state $15,000.
>
> **7. Subsequent events.** The Company evaluated events through March 19, 2027, the date the statements were available to be issued. No events required recognition or disclosure.

Things a reviewer should notice:

- **Note 1:** the receivable expedient comes from [ASU 2025-05](https://storage.fasb.org/ASU%202025-05.pdf), effective for years beginning after December 15, 2025. It is an election and must be disclosed.
- **Note 5:** the lease is a related party transaction even though the terms look ordinary. The note does not say "arm's length," because nobody has support for that.
- **Note 6:** the federal and state split of taxes *paid* is new for private companies in 2026 under [ASU 2023-09](https://storage.fasb.org/ASU%202023-09.pdf).

---

## Step 7: Inquiries, Representations, and Completion

- Inquiries covered every [required area](../sections/AR-C-90-Review-Engagements.md#4-inquiries-of-management-and-others-required), and the answers were written down. Use the [inquiry workpaper](../workpapers/review-inquiries-wp.md).
- **Going concern:** income and operating cash flow are positive, debt is current, and the current ratio is 2.19. Management identified no conditions that raise substantial doubt. The firm knew of none.
- **Representation letter:** dated March 19, 2027, the report date, and signed by Ms. Reyes and the controller, with this schedule attached:

```
Cedar Ridge Cabinets, Inc.
Summary of Uncorrected Misstatements, Year Ended December 31, 2026

Description                         Pre-tax income   Liabilities   Net income
December freight bill not accrued   $6,000 over      $4,500 under  $4,500 over

We believe the effect is immaterial, individually and in the aggregate,
to the financial statements as a whole.
```

(Liabilities are understated by the $6,000 payable, less the $1,500 of tax overstated.)

- Before dating the report, the engagement partner concluded that ethical requirements, including independence, were met.

---

## Step 8: The Report

No departure, no going concern section, and no emphasis paragraph is needed, so the firm uses the [standard review report](../templates/reports/review-standard.md) with these facts:

| Blank | Filled in |
|-------|-----------|
| Addressee | To the Board of Directors and Stockholder of Cedar Ridge Cabinets, Inc. |
| Statements | Balance sheet as of December 31, 2026, and the related statements of income and retained earnings, and cash flows for the year then ended, and the related notes |
| Framework | Accounting principles generally accepted in the United States of America |
| Date | March 19, 2027 |

### What if Ms. Reyes had refused the inventory write-down?

The $35,000 error is above materiality of $14,000 and is confined to inventory and its tax effect. It is a known departure: material, but not pervasive. The conclusion is **qualified**:

```
Basis for Qualified Conclusion

The Company has stated certain discontinued inventory at cost. Accounting
principles generally accepted in the United States of America require that
it be stated at the lower of cost and net realizable value. If this
inventory had been stated at net realizable value, inventories would be
decreased by $35,000, income taxes payable would be decreased by $8,750,
and net income and stockholder's equity would be decreased by $26,250 as
of and for the year ended December 31, 2026.
```

### What if there were no count records for the inventory?

That is not a departure. Nobody knows what the number should be. If other procedures did not fill the gap, the firm would [withdraw](../templates/reports/review-scope-limitation.md) and issue no report.

---

## Try It

1. If the $60,000 order had *not* been counted in inventory, what else would need correcting? *(Inventory is understated and cost of goods sold is overstated by its cost: at 70%, $42,000. The net pre-tax effect of the error is then $18,000, not $60,000.)*
2. If the freight bill were $16,000, could management leave it uncorrected? *(No. It is above $14,000, so it is material. The conclusion would be qualified unless it is posted.)*
3. If the shareholder's lease had no note, would the report change? *(Yes. An omitted related party disclosure is a departure. Ask for the note. If refused, qualify and include the missing information when practicable.)*

---

**Related:** [Review case studies](review-case-studies.md) | [Reporting case studies](reporting-case-studies.md) | [Materiality](../advanced-topics/materiality-guidance.md) | [Analytics workpaper](../workpapers/review-analytical-procedures-wp.md)

*Last Updated: December 2026*

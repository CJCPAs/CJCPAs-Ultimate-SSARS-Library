# Subsequent Events in SSARS Engagements

*Educational only, provided "as is." Not professional advice. See the [full disclaimer](../README.md#%EF%B8%8F-important-disclaimer).*

## Overview

A subsequent event happens after the balance sheet date but before the statements are issued or available to be issued. The accounting question is always the same: **did the condition exist at the balance sheet date?**

Use this page with the [subsequent events workpaper](../workpapers/subsequent-events-wp.md).

---

## The Two Types (ASC 855)

| | Recognized (Type I) | Nonrecognized (Type II) |
|---|---|---|
| Condition | Existed at the balance sheet date | Arose after it |
| Numbers | Adjust | Do not adjust |
| Disclosure | Only if needed to keep the statements from being misleading | Disclose the nature and an estimate of the effect (or that one cannot be made) if leaving it out would be misleading |

### Sorting examples (December 31 year end)

| Event | Type | Why |
|-------|------|-----|
| A lawsuit over an October injury settles in February | I | The injury had happened. The settlement shows the amount |
| A customer in long decline files for bankruptcy in January | I | It was already failing at year end |
| A healthy customer goes under after a January fire | II | The cause came later |
| Year-end stock sells in January at a loss because it was obsolete | I | It was obsolete at year end |
| The warehouse burns down in February | II | New event |
| The company buys a competitor in March | II | New event. The acquisition may need its own disclosures |
| The shareholder sells the company in February | II | New event |
| The bank calls a loan over a covenant broken on December 31 | Look at debt classification | See below |

---

## How Long Do You Look?

- Most private companies evaluate events through the date the statements are **available to be issued**: complete, in the form GAAP requires, with all approvals obtained. The notes must disclose that date.
- SEC filers use the issuance date. They are not covered further here.
- Your report cannot be dated before that work is finished. In practice the evaluation date in the note, the report date, and the representation letter date should match in a review.
- If statements are revised, the notes disclose the original evaluation date and the revised one.

---

## What Each Service Requires

| Service | Requirement |
|---------|-------------|
| **Preparation, compilation** | No subsequent events procedures. If you learn of an event, ask management to consider it. If the statements then contain a departure, treat it like any other |
| **Review** | Inquire about subsequent events. Ask management to consider any you learn of. Obtain a written representation that they have been adjusted or disclosed |

Your firm's tax, payroll, and bookkeeping staff often know first. Ask them before you date the report.

### Better questions

1. "What is your cash balance today, and what is owed on the line?"
2. "Have any large customers stopped paying, or any large returns come in?"
3. "Anything new with the lawsuit?"
4. "Any new loans, guarantees, leases, purchases, or sales of equipment?"
5. "Any fires, floods, thefts, or system outages?"
6. "Has anyone important left? Any talks about selling the business?"

---

## Debt: Where Later Events Change the Balance Sheet

If a covenant was broken at year end and the lender can demand payment, the debt is generally **current**. Two later events can change that:

| Later event | Effect |
|-------------|--------|
| Before the statements are available, the lender waives its right to demand payment **for more than one year** after the balance sheet date (or operating cycle, if longer) | Noncurrent treatment may be allowed. It is not if the borrower will probably fail the same covenant again within that year ([Deloitte Roadmap: Debt, 13.5](https://dart.deloitte.com/USDART/home/codification/liabilities/asc470-10/roadmap-debt/chapter-13-balance-sheet-classification/13-5-credit-related-covenant-violations)) |
| Short-term debt is replaced with long-term financing before the statements are available | Noncurrent treatment may be allowed if the conditions in ASC 470-10-45-14 are met |

A waiver that covers only the past violation, or runs for 90 days, is not enough. Get the waiver letter and read the dates.

---

## Worked Example

**Facts.** Lakeside Supply is a wholesaler with a December 31, 2026 year end. Its statements are due to the bank March 31, 2027. Review materiality is $20,000. On March 10 you learn:

1. **Boone Builders** owed $120,000 at year end. It filed for bankruptcy February 8. It had been more than 120 days late since October. Counsel expects 10 cents on the dollar. The allowance includes $15,000 for Boone.
2. **A truck fire** on January 20 destroyed $90,000 of goods. Insurance covers $80,000.
3. **A January bonus** of $25,000 was declared January 15 for work done in 2027.

**Analysis**

| Event | Type | Calculation | Result |
|-------|------|-------------|--------|
| Boone | I | Expected loss $120,000 x 90% = $108,000, less $15,000 already recorded | Increase the allowance and expense by **$93,000** |
| Truck fire | II | Loss $90,000 - $80,000 insurance = $10,000 | No adjustment. The net loss is below materiality; consider whether users would still want to know |
| Bonus | Neither | It relates to 2027 work | No 2026 effect |

$93,000 is far above materiality. If the controller says, "The bankruptcy was in February, so it's a 2027 problem," that is the mistake this rule exists to prevent. The evidence is the October aging.

**Note after adjustment:**

```
NOTE 11: SUBSEQUENT EVENTS

The Company has evaluated subsequent events through March 24, 2027, the
date the financial statements were available to be issued. No events
requiring disclosure were identified.
```

The Boone loss is already in the numbers. It needs no subsequent event note, but the concentration or credit loss notes may need updating.

---

## Facts You Learn After the Report Date

You have no duty to keep performing procedures after the report date. But you cannot ignore what you learn. The following summarizes AR-C 90; for a compilation, AR-C 80 also has requirements when you learn the information was wrong.

### Before the report is released

1. Discuss it with management. Decide whether the statements need revision.
2. **Management revises:** perform review procedures on the revision. Then either
   - **redate** the report (extends your subsequent events work and the representation letter to the new date), or
   - **dual-date** it: "March 24, 2027, except for Note 12, as to which the date is April 5, 2027" (limits the later work to that note).
3. **Management will not revise:** modify the conclusion, or withdraw. Do not release the original report.

### After the report is released

1. Discuss it with management. Would the fact have changed your report? Are people still relying on the statements?
2. **Management revises:** perform the procedures needed, issue a new report, and make sure holders of the old statements are told. If your conclusion on the revised statements differs from the original one, AR-C 90 requires an emphasis-of-matter paragraph giving the date of the previous report, a description of the revisions, and the reasons for them.
3. **Management will not revise, or will not tell users:** tell management you will act to prevent reliance on your report. Then do so. **Call your attorney and insurer before you contact anyone outside the client.** Confidentiality rules and state law affect what you can say.

### Example

Three weeks after release, you learn that $150,000 of year-end inventory belonged to a consignor. Materiality was $20,000. The bank has the report. This would have changed your conclusion, and someone is relying on it. The bank needs revised statements, not a correction in next year's file.

---

## Common Errors

| Error | Fix |
|-------|-----|
| Sorting by when the event happened | Sort by when the *condition* began |
| Evaluation date missing or left over from last year | Tie it to the report date |
| Report dated before the last inquiry | Update the inquiry if a week or more has passed, then date the report |
| Taking debt out of current because "the bank is fine with it" | Get the written waiver and check its length |
| Adjusting for a casualty after year end | Disclose if significant. Do not adjust |

---

## Related Resources

- [Subsequent events workpaper](../workpapers/subsequent-events-wp.md)
- [Going concern](going-concern-guidance.md)
- [AR-C 90](../sections/AR-C-90-Review-Engagements.md)
- [AICPA AR-C sections](https://www.aicpa-cima.com/resources/download/aicpa-ssarss-currently-effective)

*Last Updated: December 2026*

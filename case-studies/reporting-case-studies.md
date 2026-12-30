# Reporting Case Studies

*Educational only, provided "as is." Not professional advice. See the [full disclaimer](../README.md#%EF%B8%8F-important-disclaimer).*

## Overview

These hypothetical cases are about one decision: **what does the report say?** Try to answer each before reading the resolution. Report excerpts are educational, not AICPA text. Compare them with the [current AR-C sections](https://www.aicpa-cima.com/resources/download/aicpa-ssarss-currently-effective).

| Case | Question |
|------|----------|
| [1](#case-1-no-depreciation-in-a-compilation) | Known departure in a compilation |
| [2](#case-2-the-same-departure-in-a-review) | Same departure in a review |
| [3](#case-3-leases-left-off-the-balance-sheet) | Is it pervasive? |
| [4](#case-4-tax-basis-statements-labeled-gaap) | Wrong framework label |
| [5](#case-5-one-missing-note) | One missing note, or all of them? |
| [6](#case-6-substantial-doubt-remains) | Going concern section or emphasis? |
| [7](#case-7-not-independent-and-no-notes) | Two modifications in one compilation report |
| [8](#case-8-this-year-reviewed-last-year-compiled) | Comparative statements, different services |
| [9](#case-9-a-schedule-behind-the-statements) | Supplementary information |

---

## Case 1: No Depreciation in a Compilation

**Facts.** Oak Lane Farm Supply (GAAP, full notes) will not record depreciation. "The equipment is worth more than we paid." You help the owner compute it: $48,000 for the year, $190,000 accumulated. The company is an S corporation, so there is no income tax effect. You are independent.

**Resolution.** This is a known departure. Because you know the effects, you state them in a separate paragraph:

```
Accounting principles generally accepted in the United States of America
require that the cost of equipment be depreciated over its estimated
useful life. Management has informed us that the Company has not recorded
depreciation. If depreciation had been recorded, equipment and
stockholders' equity as of December 31, 2026, would each be decreased by
$190,000, and net income for the year then ended would be decreased by
$48,000.
```

**Watch for:** do not write that the statements "are not in accordance with GAAP." That is an adverse opinion, and a compilation report cannot contain one. If the departures are so serious that a paragraph cannot explain them, withdraw.

---

## Case 2: The Same Departure in a Review

**Facts.** The same company, now under review. Materiality is $12,000. Total assets are $2,400,000.

**Resolution.** Equipment is overstated by $190,000, or 7.9% of total assets. It is material. It is confined to equipment, equity, and one expense, so most accountants would call it not pervasive. The conclusion is **qualified**.

- *Basis for Qualified Conclusion:* describe the departure and the amounts above. This section goes **before** the conclusion.
- *Qualified Conclusion:* "Based on our review, except for the effects of the matter described in the Basis for Qualified Conclusion paragraph, we are not aware of any material modifications..."

**What changed from Case 1?** The facts did not. The service did. A compilation report describes; a review report concludes.

---

## Case 3: Leases Left Off the Balance Sheet

**Facts.** Quick Cuts Salons (reviewed) has twelve leased shops and will not apply ASC 842. Unrecorded right-of-use assets and lease liabilities are about $3,100,000 each. Recorded total assets are $900,000, and recorded liabilities are $500,000.

| | As presented | If leases were recorded |
|---|---:|---:|
| Total assets | $900,000 | $4,000,000 |
| Total liabilities | $500,000 | $3,600,000 |
| Equity | $400,000 | $400,000 |
| Liabilities to equity | 1.25 | 9.00 |

**Resolution.** Income barely changes, but the balance sheet is a different balance sheet. The missing amount is more than three times recorded assets, and the lease notes are missing as well. That points to **pervasive**, so the conclusion is **adverse**:

```
Adverse Conclusion

Based on our review, due to the significance of the matter described in
the Basis for Adverse Conclusion paragraph, the financial statements are
not in accordance with accounting principles generally accepted in the
United States of America.
```

**Better answer for the client.** Ask whether the bank would accept tax-basis or other special purpose framework statements. ASC 842 does not apply to tax-basis statements, and the report could then be unmodified. Decide this *before* the engagement letter is signed. See [Case 4](#case-4-tax-basis-statements-labeled-gaap) for what that requires.

---

## Case 4: Tax-Basis Statements Labeled GAAP

**Facts.** You compile statements for a dental practice. The books follow the tax return: Section 179 expensing and no allowance for credit losses. The headings say "Balance Sheet" and "Income Statement," and there are full notes.

**Resolution.** Do not report a long list of GAAP departures. Fix the label. With management's agreement:

1. Retitle the statements, for example "Statement of Assets, Liabilities, and Equity - Income Tax Basis"
2. Name the income tax basis in the first paragraph of the report. If management had a choice of frameworks, say it is responsible for deciding that this one is acceptable
3. Add a paragraph pointing to the note, saying the basis is one other than GAAP
4. Have the notes describe the basis and how it differs from GAAP. Dollar amounts of the differences are not required
5. Make sure the engagement letter names the same basis

If the practice's lender requires GAAP, relabeling does not satisfy the loan. Ask first.

---

## Case 5: One Missing Note

**Facts.** A contractor's statements have twelve good notes. The owner deletes the thirteenth: a $600,000 guarantee of his brother's loan. He says, "You can omit disclosures in a compilation. I read it."

**Resolution.** He read half of it. The election covers **substantially all** disclosures. Leaving out one note is a **departure**, and here it looks designed to hide something.

- Ask why. Explain the choices: restore the note, or omit substantially all notes.
- If he keeps the other twelve, describe the missing information in a departure paragraph.
- If he drops all notes *in order to hide the guarantee* from the bank, you know the omission is meant to mislead. **Do not issue the report.**

**In a review** there is no omit-all option. The missing note leads to a qualified or adverse conclusion, with the omitted information included when practicable.

---

## Case 6: Substantial Doubt Remains

**Facts.** A reviewed manufacturer lost $420,000, and its $1,500,000 line matures in five months. The bank has not agreed to renew. Management's plan is to "find another lender." The note says that substantial doubt exists. Staff drafted this:

```
Emphasis of Matter

As discussed in Note 2, if the Company is unable to renew its line of
credit, there may be substantial doubt about its ability to continue as a
going concern. Our conclusion is not modified with respect to this matter.
```

**What is wrong?** Two things. It uses an emphasis paragraph where a **separate, specifically headed section** is required, and it is **conditional** ("if," "may be").

**Resolution.** Replace it with a section headed "Substantial Doubt About the Entity's Ability to Continue as a Going Concern" that states that substantial doubt exists. Wording is in the [going concern template](../templates/reports/review-emphasis.md#going-concern-example-expanded).

| If instead... | Report |
|---------------|--------|
| The bank signed a two-year renewal before the statements were available, and that resolves the doubt | Emphasis paragraph is optional |
| The note left out the maturity or the doubt | Qualified or adverse conclusion |
| Management would not evaluate going concern at all | Not enough evidence, or a departure. Resolve it, modify for the departure, or withdraw |
| The engagement were a compilation | No equivalent required section that we could confirm. An added paragraph is optional |

---

## Case 7: Not Independent and No Notes

**Facts.** You compile monthly statements, with no notes or cash flow statement, for a company in which you own 5%.

**Resolution.** Three paragraphs, in this order:

1. The standard paragraph, leaving out references to notes and cash flows
2. The omitted-disclosures paragraph, covering the notes **and** the statement of cash flows
3. "I am not independent with respect to [Company]." This is always last

The word "Independent" does not appear in any title. If you give the ownership as a reason and you *also* sign the company's checks, you must give both. Use [Template 1](../templates/reports/compilation-combined-modifications.md).

---

## Case 8: This Year Reviewed, Last Year Compiled

**Facts.** A client moves up from a compilation (2025, full notes) to a review (2026). The bank wants both years side by side. Your firm did both.

**Resolution.** Every period presented must be covered by a report that is right for the service performed for it. Options:

1. Review 2025 also, and report on both years. You need analytics, inquiries, and representations for 2025
2. Issue the review report on 2026, with an **other-matter paragraph** covering the 2025 compilation. Say who performed it, its date, that the 2025 statements were not audited or reviewed, and that no opinion, conclusion, or assurance is expressed on them

```
Other Matter

The accompanying financial statements of [Company] as of December 31,
2025, and for the year then ended were compiled by us. Our report dated
March 6, 2026, stated that we did not audit or review those financial
statements and, accordingly, we do not express an opinion, a conclusion,
nor provide any assurance on them.
```

**Traps:** if the 2025 statements left out substantially all disclosures, they generally cannot be shown beside statements that include them. Label columns clearly. Read the comparative-statement requirements in AR-C 90 for your exact combination; they are detailed, and we could not confirm the exact wording for this one.

---

## Case 9: A Schedule Behind the Statements

**Facts.** A reviewed retailer attaches a schedule of sales and margin by store. Each page of the schedule comes from the accounting records. You did not perform review procedures on it.

**Resolution.** Say so. Readers otherwise assume your report covers it.

| You... | The other-matter paragraph says |
|--------|----------------------------------|
| Applied review procedures to it | It is management's responsibility, it comes from the records, it was subjected to the review procedures applied to the basic statements, and you are not aware of any material modifications |
| Did not | It is presented for additional analysis, is management's responsibility, was not audited or reviewed, and you express no opinion, conclusion, or assurance on it |

Do not write "representation of management." That is older wording. The current phrase is "responsibility of management." If the schedule disagrees with the statements, fix that first.

---

## Decision Summary

| Situation | Compilation | Review |
|-----------|-------------|--------|
| Material departure, not pervasive | Separate paragraph | Qualified |
| Material and pervasive | Withdraw if a paragraph is not adequate | Adverse |
| Not enough evidence | Not applicable. Withdraw if known-bad information is not fixed | Withdraw |
| Not independent | Disclose, last paragraph | No report |
| Substantially all disclosures omitted | Separate paragraph, unless misleading | Departure; points to adverse |
| Substantial doubt remains, well disclosed | Optional paragraph | Required separate section |

---

**Related:** [Report templates](../templates/reports/) | [Complete review example](complete-review-example.md) | [Compilation cases](compilation-case-studies.md)

*Last Updated: December 2026*

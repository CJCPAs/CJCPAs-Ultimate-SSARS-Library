# Related Party Transactions in SSARS Engagements

*Educational only, provided "as is." Not professional advice. See the [full disclaimer](../README.md#%EF%B8%8F-important-disclaimer).*

## Overview

Closely held companies deal with their owners constantly: the owner's LLC owns the building, the owner lends money, a sister company shares payroll. These dealings are legal and normal. They matter because the terms may not be what strangers would agree to, and because readers cannot tell unless the notes say so.

GAAP is in [ASC 850](https://viewpoint.pwc.com/dt/us/en/pwc/accounting_guides/financial_statement_/financial_statement___18_US/chapter_26_related_p_US/264_related_party_re_US.html) (link is to PwC's guide). The rules below are paraphrased. Check the Codification for the exact text.

---

## Who Is a Related Party?

| Related party | Common small-company example |
|---------------|-----------------------------|
| Affiliates, meaning entities that control, are controlled by, or are under common control with the client | A real estate LLC with the same owner |
| Principal owners (more than 10% of voting interests) and their immediate families | A 25% shareholder; that shareholder's spouse |
| Management and their immediate families | The CFO's son who is paid as a consultant |
| Equity method investees | A 40% interest in a joint venture |
| Trusts for employees, such as a pension plan the company manages | The company's profit-sharing trust |
| Anyone else who can significantly influence management or operating policies, so that one side may not fully pursue its own interests | A franchisor or lender with real operating control, depending on the facts |

---

## What Must Be Disclosed (GAAP)

For **material** related party transactions, other than ordinary compensation, expense allowances, and similar items in the normal course:

1. The nature of the relationship
2. A description of the transactions for each period presented, including those with no amount or a nominal amount
3. The dollar amount for each period presented, and the effect of any change in how terms are set
4. Amounts due to or from related parties at each balance sheet date, with the terms and manner of settlement if not otherwise apparent

Two rules people miss:

- **Do not write "arm's length" unless management can prove it.** The note may claim terms equal to those of an independent deal only if that can be substantiated.
- **Common control can require disclosure even with no transactions.** If the client and other entities are under common ownership or management control, and that could make results significantly different from those of a stand-alone company, disclose the control relationship.

Receivables from owners and affiliates are shown separately, not buried in trade receivables. A note receivable from a shareholder for the purchase of stock is generally presented as a reduction of equity.

---

## Your Responsibility by Service

| Service | What SSARSs expect |
|---------|--------------------|
| **Preparation** | No related party procedures. If you know of an undisclosed material transaction and other notes are included, that is a departure to correct or disclose |
| **Compilation** | No inquiries required. Act on what you know: ask for the disclosure, and if refused, describe the departure in the report or withdraw |
| **Review** | **Inquire** about related parties and transactions, including their purpose. Consider the answers against what you know. Obtain **written representations** that all have been disclosed to you and are properly accounted for and disclosed |

If substantially all disclosures are omitted (preparation or compilation only), a missing related party note is not a separate departure. But if leaving it out would *mislead* users, do not issue the statements on that basis. A $400,000 "account receivable" that is really a loan to the owner is an example, and so is an asset that will never be collected.

---

## Finding Them

You already have most of what you need. Look at:

- [ ] Tax return: Schedule K-1s, Schedule L shareholder loan lines, rent and interest payments
- [ ] Bookkeeping: vendors with the owner's last name or home address; round-number transfers; accounts called "due to/from," "exchange," or "officer"
- [ ] Loan agreements: guarantors, borrowers other than the client, cross-collateral
- [ ] Leases: who signed for the landlord?
- [ ] Insurance policies: named insureds you do not recognize
- [ ] State business registry: other entities at the same address

**Questions that work better than "Do you have any related parties?"**

1. "What other businesses do you or your family own any part of?"
2. "Who owns your building, trucks, and equipment?"
3. "Did the company pay any bills this year for you, your family, or another business?"
4. "Who owes the company money besides customers? Whom does it owe besides vendors and the bank?"
5. "Is anyone guaranteeing the company's debt, or is the company guaranteeing anyone else's?"

---

## Common Situations

### The owner's building

The client leases from an LLC with the same owner. Under ASC 842:

- Private companies may use the **written** terms, without judging whether they are legally enforceable, to decide whether a lease exists and how to account for it ([ASU 2023-01](https://storage.fasb.org/ASU%202023-01%E2%80%94Leases%20(Topic%20842)%E2%80%94Common%20Control%20Arrangements.pdf)). An oral lease does not qualify for this relief.
- Leasehold improvements are amortized over their useful life to the common control group while the lessee controls the use of the asset. That part applies to all entities.
- The company may also need to consider whether the LLC is a **variable interest entity** it must consolidate. A private company can elect not to apply VIE guidance to entities under common control if the conditions are met. The election covers *all* qualifying entities, and extra disclosures are required ([ASU 2018-17](https://storage.fasb.org/ASU%202018-17.pdf)). Guaranteeing the LLC's mortgage is the usual fact that raises this question.

### Loans to the owner

Ask: Is there a note? Interest? A due date? Has anything ever been repaid? If not, the balance may really be compensation or a distribution. It should not sit in current assets unless it will be collected within a year (or operating cycle).

Loans between entities under common control are outside the credit loss model in ASC 326-20. Other related party loans are not excluded just because the parties are related. Tax rules on below-market loans are separate; talk to the tax preparer.

### Loans from the owner

Check the bank's subordination agreement. A loan "due on demand" is a current liability even if the owner says he will never call it, unless there is a written waiver or refinancing that supports another classification.

### Shared costs

If a sister company pays the office staff for both businesses, find out how the cost is split and whether the client pays its share. If not, the client's profit is overstated compared with a stand-alone company. Disclosure is what fixes this.

---

## Worked Example

**Facts.** Harbor Fabrication (reviewed) rents its plant from Pier LLC, owned by Harbor's sole shareholder. For 2026:

- Rent paid: $20,000 a month, or $240,000. The controller shows you two listings for similar space at about $12,000 a month.
- In June, Harbor advanced Pier $75,000 with no note. Nothing has been repaid. The controller put it in accounts receivable.
- Harbor guarantees Pier's mortgage, which had a balance of $1,100,000 at year end.
- Harbor's pre-tax income is $300,000. Materiality is $15,000.

**What the numbers say.** Rent above the listings is ($20,000 - $12,000) x 12 = **$96,000**, or 32% of pre-tax income. A bank reading this would think Harbor earns less than it could under other ownership. GAAP does not require restating rent to market. It does require disclosure.

**What you do:**

1. Ask why the rent is $20,000. (Answer: it matches the mortgage payment.)
2. Ask how and when the $75,000 will be repaid. If there is no intention or ability to repay, it is a distribution. If it is a real loan, reclassify it out of trade receivables, usually to noncurrent.
3. Ask whether Harbor has made the private company VIE election. If not, consolidation of Pier must be evaluated.
4. Get the note. Get the representation.

**Note:**

```
NOTE 8: RELATED PARTY TRANSACTIONS

The Company leases its plant from Pier LLC, which is wholly owned by the
Company's shareholder. The lease runs through [date] and requires monthly
payments of $20,000. Lease cost for 2026 was $240,000. See Note 6.

In June 2026 the Company advanced $75,000 to Pier LLC. The advance is
unsecured, bears no interest, and is due [terms]. The full amount was
outstanding at December 31, 2026, and is included in due from related
party.

The Company guarantees Pier LLC's mortgage note, which had an outstanding
balance of $1,100,000 at December 31, 2026, and matures in [year]. The
guarantee would require payment if Pier LLC defaults.
[If elected: The Company has elected not to apply variable interest
entity guidance to Pier LLC. Add the disclosures that election requires.]
```

What the note does **not** say: that the rent is at market. The evidence points the other way.

**If the owner refuses the note:** qualified or adverse conclusion. Describe the relationship and amounts in the basis section when practicable. Do not use an emphasis paragraph to fill in for a missing note. An emphasis paragraph is only for matters the statements already disclose properly.

---

## Red Flags

- A sale to a related party in the last week of the year, especially if it creates the profit
- Property bought from the owner at a round number with no appraisal
- Payments to an entity with no website, employees, or invoices
- Loans "repaid" on December 30 and re-advanced on January 3
- Management that is slow or vague when you ask who owns something

These can also be signs of [fraud](fraud-guidance.md).

---

## File Checklist

- [ ] List of related parties, with source (carry it forward and update it yearly)
- [ ] Each material transaction: amount, terms, business purpose
- [ ] Year-end balances, and support for collectability
- [ ] Common control: VIE election or analysis
- [ ] Note read against the disclosure list above
- [ ] "Arm's length" wording removed or supported
- [ ] Representations included (review)

---

## Related Resources

- [Representation letter, items 13-14](../templates/representation-letters/review-representation.md)
- [Compilation case: related party loans](../case-studies/compilation-case-studies.md)
- [Real estate guide](../industry-guides/real-estate-ssars-guide.md)
- [Complete review example, Note 5](../case-studies/complete-review-example.md)

*Last Updated: December 2026*

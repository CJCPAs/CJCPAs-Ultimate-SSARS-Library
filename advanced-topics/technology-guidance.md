# Technology Considerations in SSARS Engagements

*Educational only, provided "as is." Not professional advice. See the [full disclaimer](../README.md#%EF%B8%8F-important-disclaimer).*

## Overview

No AR-C section is about technology. The same rules apply whether you work on paper or in the cloud: understand what you need to, get enough evidence, document it, protect client information, and take responsibility for the result. This page covers where technology creates mistakes.

---

## Remote Engagements

You may do a preparation, compilation, or review entirely by video, phone, and portal. SSARSs do not require a site visit. What changes is how you confirm things.

| Risk | What to do |
|------|------------|
| You are not sure who answered | Get inquiry answers on a call. Note name, title, date, and topics. Use email to confirm, not to replace, the conversation |
| Answers are written by one person for another | Speak with the person responsible for that area |
| Documents may be altered | For important items, use read-only online access or have the bank send it. Compare totals to a second source |
| You never see the operation | Ask for a video walk-through of inventory or a job site if a balance does not make sense. That is an option, not a requirement |
| Late surprises | Ask again about subsequent events on the day you date the report |

**Example.** A PDF bank statement shows $212,000. The online feed shows $121,000. Transposed digits are possible, and so is an edited PDF. Ask for direct access. Do not accept a second PDF as the answer.

---

## Electronic Signatures

Engagement letters and representation letters must be signed. SSARSs do not require ink. Keep:

- [ ] The signed document and the audit trail (who, when, from what email)
- [ ] Evidence that the signer has the authority to sign
- [ ] For the representation letter, a **letter date equal to the report date**, even if the signing stamp is a day off. The signed letter must be in hand before you release the report

Do not let staff sign for the client "with permission," and do not send the owner's letter to the bookkeeper's email. Your own report may carry a printed or electronic firm signature.

---

## Cloud Accounting and Bank Feeds

| Problem | Why it matters | Check |
|---------|----------------|-------|
| The books change after you finish | The statements no longer agree with the ledger | Export and save the trial balance. Set a closing date with a password |
| Feeds duplicate or drop entries | Cash and expenses are wrong | Reconcile to the statement, not the feed |
| Automatic rules miscode | Loan payments posted all to expense; owner draws to supplies | Scan each account for items that do not belong |
| Sales app posts net deposits | Revenue and fees are both understated; sales tax lands in revenue | Tie gross sales to the processor's report |
| Opening equity balances left over | Prior year was not closed properly | Agree opening equity to last year's statements |

**Example.** A shop's card processor deposits $97,000 for the month. The report shows sales of $92,000, sales tax of $7,360, and fees of $2,360. Booking the deposit as revenue overstates sales by $5,000 and leaves out both the $7,360 tax liability and the $2,360 expense.

```
Dr Cash                 97,000
Dr Processing fees       2,360
   Cr Sales                       92,000
   Cr Sales tax payable            7,360
```

Net income is overstated by $7,360 until the entry is fixed ($97,000 booked, against $92,000 - $2,360 = $89,640 correct).

---

## Data Analytics in Reviews

Tools that read a whole ledger can improve a review. They do not replace the required steps. A dashboard is not an analytical procedure unless you also have:

1. An expectation **you** developed, before looking at the result
2. A view on whether the data is reliable
3. The size of difference you will accept
4. Inquiry and follow-up on anything larger
5. A record of all of this

Useful tests: sales by month and customer, invoices dated in the last and first weeks, duplicate vendor payments, entries posted on weekends or by unusual users, round-dollar entries. See [Analytical Procedures](../checklists/analytical-procedures.md).

---

## AI Tools

AI tools can draft notes, summarize a loan agreement, or suggest questions. They also make up citations and numbers with confidence. As of our December 2026 search, we did not find an AR-C requirement or an AICPA Code rule written specifically for AI. The existing duties already apply.

| Duty | What it means here |
|------|--------------------|
| Due care | You check every figure, citation, and sentence before it goes in a file or a client's statements |
| Your judgment | The tool does not decide materiality, independence, or the conclusion |
| Confidentiality (ET 1.700) | No client data goes into a tool unless your firm has approved it and its contract protects the data |
| Documentation | The file shows what *you* did and concluded. If AI output matters to the work, note how you checked it |
| Quality management | Tools are a "resource" under [SQMS No. 1](https://assets.ctfassets.net/rb9cdnjh59cm/6r2lyevVCQws0ij7ChdAFq/3a96e430f189b08abf4218ffbd3e7e16/sqms1.pdf). The firm decides which are suitable |

**Reasonable uses:** a first draft of a policy note from facts you supply; a plain-language explanation of a standard you then look up; a list of questions for a variance.

**Do not:** paste a trial balance into a free public tool; accept a paragraph number you have not opened; record AI text as if it were management's answer; let a tool write an expectation *after* seeing the actual number.

This library is itself AI-assisted. Treat it the same way: check it against the standards.

---

## Third-Party Service Providers

Before you give confidential client information to an outside provider, including contract staff or an offshore team:

- [ ] **Tell the client first**, preferably in writing (ET 1.150.040). The engagement letter is a good place. Providers of purely administrative support, such as record storage or software hosting, are treated differently
- [ ] **Have a contract** requiring confidentiality, and reasonable assurance that the provider has the procedures to keep it. The alternative is the client's specific consent (ET 1.700.040)
- [ ] **Supervise the work.** You are responsible for it (ET 1.300.040)
- [ ] **Tax return information:** sending it to a preparer outside the United States requires the taxpayer's consent first ([26 CFR 301.7216-2](https://www.law.cornell.edu/cfr/text/26/301.7216-2), [301.7216-3](https://www.law.cornell.edu/cfr/text/26/301.7216-3)). Improper disclosure can be a crime

Whether an AI vendor is a "third-party service provider" is not settled in anything we found. Treating it as one is the cautious choice. The ethics points in this section come from secondary summaries. Read the [Code](https://www.aicpa-cima.com/resources/download/aicpa-code-of-professional-conduct) before you rely on them.

---

## Protecting Client Data

The FTC's [Safeguards Rule](https://www.ftc.gov/business-guidance/resources/safeguards-rule-what-your-business-needs-know) applies to non-bank "financial institutions." The IRS says that term [includes accountants and others in the business of completing income tax returns](https://www.irs.gov/pub/opr-taxpros/2023-10-careful-wisp%28er%29-professional-responsibility-and-data-security.pdf). The IRS also publishes a sample security plan (Publication 5708). Points from the rule and FTC guidance:

- Name a qualified person to run the security program. It can be an outside provider, but you stay responsible
- Keep a written security program that fits your firm
- Firms with information on **fewer than 5,000 consumers** are excused from some parts, including the written risk assessment and written incident response plan ([16 CFR 314.6](https://www.law.cornell.edu/cfr/text/16/314.6)). They are not excused from the rest
- Report to the FTC within **30 days** of discovery if unencrypted information of **500 or more** consumers was acquired without authorization ([2023 amendment](https://www.federalregister.gov/documents/2023/11/13/2023-24412/standards-for-safeguarding-customer-information)). State breach laws are separate

Basics that stop most trouble:

- [ ] Multi-factor sign-in on email, tax, accounting, and portal accounts
- [ ] Client documents through a portal, not email attachments
- [ ] Encrypted laptops; prompt removal of access when staff leave
- [ ] Backups that you have actually tested by restoring a file
- [ ] A phone call to a known number before acting on any emailed change of bank details

---

## Workpaper Software

- Update forms before each busy season. Old report wording is an easy way to fail a peer review.
- After SSARS 26 and 27, confirm that your templates reflect them.
- Do not answer "N/A" to a program step just to clear a warning. Say why it does not apply.
- Lock the file on time. SQMS No. 1 guidance is ordinarily no more than 60 days after the report date. Record later additions with date, person, and reason.
- Make sure you can still open the file for the whole retention period if you change vendors.

---

## Independence and Technology

Setting up standard software for a client is usually permitted if the client makes the decisions and the general requirements are met. These are different and can impair independence:

- Designing or developing the client's financial information system
- Holding approval rights that let you release payments
- Running the client's system day to day as if you were management
- Hosting the client's only copy of its books or data

Before accepting administrator access to a client's accounting or bank system, decide whether you need it. View-only is usually enough. See the [ethics and independence guide](ethics-independence-guide.md).

---

*Last Updated: December 2026*

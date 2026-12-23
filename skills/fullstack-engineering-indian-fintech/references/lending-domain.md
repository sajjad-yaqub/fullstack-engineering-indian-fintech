# Lending domain reference: how the loan book breaks

Engineering practice, not law. Keys such as "RBC 30" point to regulatory.md. Where a rule says "policy", get the RE's written policy and put it in a test.

## 1. Ledger

- Post balanced entries from business events (disbursed, accrued, due, received, allocated, bounced, charged, waived, refunded, written off). Every entry carries loan ID, event ID, posting date, value date and rule version.
- Separate accounts for: principal, interest accrued not due, interest due, penal charges, fees, GST payable, bank or gateway in transit, suspense, borrower excess, interest not recognised (NPA), write-off, partner payable (co-lending), DLG received.
- A gateway success is money in transit. It becomes bank money when the bank statement shows it.
- Penal charges sit in their own account so that no interest can accrue on them.
- Never post DLG money to the borrower's loan. The borrower still owes the full amount.
- Loan system and general ledger reconcile daily, per account, not just in total.

Invariants to test on every event and nightly on the whole book
- Debits equal credits, per entry and per loan.
- Sum of principal repaid, waived, written off and outstanding equals principal disbursed.
- Rebuilding a loan from its events gives the stored balances exactly.
- A closed loan has zero in every account, with no open mandate and no unallocated receipt.

## 2. Time

- Posting date is when you booked it. Value date is when it counts. Interest and days past due use value date. Never edit history: a late or backdated receipt reverses and rebooks from its value date, recomputing accrual, charges and days past due.
- Day-end is a restartable, idempotent job per loan and business date. If it is missed, run each missed date in order. Freeze a closed period; later corrections post in the open period with the old value date.
- State which day counts: include the disbursal day or the repayment day, not both.
- When a due date falls on a holiday, policy decides whether debit moves and whether extra interest accrues. The borrower must not become overdue because your file missed a bank holiday.

Day-count case (matches the RBI illustration, IRACP 19). Due 31 March, unpaid at day-end:

| Day-end | Days past due | Tag |
|---|---|---|
| 31 March | 1 | SMA-0 |
| 30 April | 31 | SMA-1 |
| 30 May | 61 | SMA-2 |
| 29 June | 91 | NPA |

The due date itself is day 1. Starting at 1 April puts every tag a day late.

## 3. Interest and schedule

- Accrue daily on principal outstanding. Round once, at the point policy states, and keep the remainder so totals agree.
- Interest starts on the credit date, not on sanction or agreement (INT). Tranche loans accrue only on what was disbursed.
- First period is rarely a full month. Decide: broken-period interest collected separately, or a longer first period. Show it in the KFS.
- The last instalment absorbs rounding. Principal column sums to the amount disbursed exactly.
- EMI must exceed the first period's interest, or the loan never amortises. Reject it.
- Regenerating a schedule makes a new version. Keep the old one and the reason. Dues already raised do not change.

Worked cases (monthly rate = annual / 12, half-up rounding to the paisa, last instalment adjusts)

| Loan | EMI | Last EMI | Total interest |
|---|---|---|---|
| ₹1,00,000, 12%, 12 months | ₹8,884.88 | ₹8,884.85 | ₹6,618.53 |
| ₹20,000, 15%, 24 months | ₹969.73 | ₹969.79 | ₹3,273.58 |

APR cases (monthly IRR on net disbursed, times 12)
- Second loan with ₹400 fees, so ₹19,600 net: 17.07%, which matches the KFS illustration in RBC Annex I. Using the EMI rounded to ₹970 gives 17.10%. State in the test which one you compute.
- First loan with a ₹2,000 fee, so ₹98,000 net: 15.85%.

## 4. Receipts, excess and suspense

- Ingest in two steps: store the raw notice once (unique on provider and reference), then allocate.
- Allocation order comes from policy: oldest due first or by component. Test a receipt that is one paisa short, exact, one paisa over, and early.
- Unidentified money goes to suspense with an owner and an age limit. Never guess the loan from a name or an amount.
- Excess goes to a borrower-excess account. Policy says adjust or refund; the borrower is told. Do not treat it as income or silently count it as prepayment.
- Duplicate payments (UPI and mandate on the same day) are normal. Pause a mandate debit when another payment for that due is pending, and refund the second.
- A refund goes to the source or to the borrower's verified account, never to an account typed into a support chat. It needs maker and checker, its own reference and the same unknown-state handling.
- Bounce after allocation: reverse the allocation and restore the due and days past due from the value date. Charge the bounce fee once per presentation, and only if it was disclosed.

## 5. Payment states

- States: created, sent, unknown, succeeded, failed, reversed. Timeouts and "pending" are unknown. Only the provider's final answer, or the bank statement, leaves unknown.
- A success can arrive after a failure. Accept it, post it and raise a break.
- Disbursal: verify the account and name match, reserve, send once. While unknown, block a second payout on that loan, block cancellation and block switching to another provider. That is how loans get paid out twice.
- Interest starts, and the cooling-off clock runs, from confirmed credit. If the payout is returned, reverse everything: no interest, no EMI, no bureau record.
- Webhooks: verify the signature on the raw body, store, answer fast, process from a queue. Expect duplicates, disorder and gaps. Poll for anything still open after a set age. Take the amount from the provider's record, not from the browser redirect.
- Mandate states: created, sent, active, rejected, paused, cancelled, expired. Check the mandate cap covers the EMI after a rate rise and any charges you intend to debit. Give each return code a policy: retry, wait for salary date, fix the mandate, or stop.

## 6. Reconciliation

- Match three ways each day: your ledger, the provider's settlement file, the bank statement. Match on reference and amount, never on count and total alone.
- Expect settlement net of fees, split over days, and merged across products.
- Classes of break: in ours only, in theirs only, amount differs, date differs, duplicate. Each has an owner, an age, a money value and an escalation limit.
- Check completeness first: a missing or repeated file must stop the run, not pass with zero breaks.
- Do not auto-write-off small differences without a limit, a checker and a report.

## 7. Delinquency and NPA

- Compute days past due from the oldest unpaid due, not from the last payment. A part payment does not reset it.
- Tag at borrower level, so link a borrower's loans by verified identity. A duplicate customer record hides an NPA.
- NPA entry: stop recognising interest, reverse interest recognised but unpaid, keep accruing in a memorandum account because the borrower still owes it.
- Upgrade only when all arrears on all the borrower's loans are zero. "Below 90 days again" is not an upgrade.
- Regulatory classification and accounting impairment stages are different. Store both.
- No override of a tag without a maker, a checker and a reason. Alert on a loan that turns standard on the last day of a quarter, and on a new loan that repays an old one.

## 8. Rate reset

- Store benchmark, spread, reset dates and the date each new rate applies. Accrue piecewise across the change.
- On reset, recompute from outstanding principal and offer the choices in RBC 31. Record the choice, or the disclosed default.
- Guard: tenor within policy and age limits; EMI above interest; mandate cap enough. Re-register the mandate before the higher debit.
- Test a rise, a cut, two resets in one cycle, and a reset on an overdue loan.

## 9. Prepayment, settlement, closure

- Foreclosure quote: principal, interest to the date, dues, disclosed charges, minus excess. Give it a validity date. Money in after that is a part payment until requoted.
- Whether a charge is allowed depends on lender type, borrower type, purpose, floating or fixed at the time, sanction date and limit (RBC 34). Make it a decision table with a test per row.
- Part prepayment: offer lower EMI or shorter tenor, by policy. Reissue the schedule.
- Settlement: record waived amounts by component, the approver, the due date and what happens on failure. It closes as "settled", not "closed". A write-off keeps the claim alive, so later recoveries still post.

Closure checklist, all automatic, each with evidence
1. All accounts zero; excess refunded.
2. Mandate cancelled, and in-flight debits caught and refunded.
3. No-dues letter issued.
4. Property documents returned and charge or lien released within 30 days (RBC 35). Device restrictions lifted within the hour (RBC-3).
5. Bureau shows closed in the next file.
6. Collections, dialler and reminder queues cleared, including at the agencies.
7. Co-lender, DLG and insurance records closed; unused premium handled as the policy says.
8. Retention clock starts.

Death of a borrower is its own path: stop calls and mandate, check insurance, deal with legal heirs.

## 10. Fraud

- Application: velocity on device, phone, bank account, address, employer and IP across all lenders and DSAs. Re-check after approval, just before payout.
- Synthetic identity: thin or very new bureau file, one phone or address with many PANs, photo reused across applications, KYC name against bank-account name. Send to review with reasons; do not reject silently.
- Mule: payout account opened recently, name mismatch, shared by several borrowers, money out within minutes. Allow payout only to the borrower's own verified account, with a cooling period after an account or mobile change.
- DSA and insider: same documents across leads, edits just before approval, one officer overriding often, own or relative's loans.
- Account takeover: SIM or device change plus a changed payout account means step-up checks and a hold.
- Fraud signals and suspicious-transaction work live in restricted tables. Never show "suspicious" to a DSA, a partner or the borrower.

## 11. Co-lending

- Split each receipt by the agreed share, to the paisa, with a rule for the odd paisa. The two books must add up to the borrower's account.
- Partner rejects or stays silent: the loan stays on the originator's book by day 15 (TDCR 115). Model that as a state.
- Exchange classification daily and take the worse tag at both lenders.
- One customer statement, one KFS, one grievance route.

## 12. Migrating a loan book

- Migrate transactions, not just balances. If only balances exist, load an opening entry per account and keep the old system readable.
- Prove it on a full copy: counts and sums per account; per-loan balance, next due, days past due and NPA tag; recomputed EMI for every loan. Explain every difference; do not net them off.
- Run old and new in parallel through at least one month-end. Compare accruals, dues and bureau files daily.
- Cut over after day-end with a written go or no-go, named approvers and a last point of rollback. After the first real debit in the new system, rollback means reconcile, not restore.
- Move with care: live mandates and their references, in-flight payments and webhooks, consent records with proof, document originals, recordings, complaint clocks, sequence numbers. Send no borrower messages from the test runs.

## 13. Offboarding a partner or vendor

Do these in order, with a dated record
1. Stop new leads, offers and presentments. Decide who serves the live loans.
2. Revoke keys, webhooks, IP allow-lists, SSO, mailboxes and shared folders. Rotate any shared secret.
3. Final reconciliation: commission, clawback, refunds, DLG and suspense.
4. Get data back in a usable format. Then get a deletion certificate that covers backups and sub-processors, except where law requires retention.
5. Tell borrowers if their contact point or recovery agency changes. Update the website lists.
6. Rehearse it once a year for the bureau, KYC, payment and hosting vendors.

## 14. Who may do what

- Four duties that never meet in one person: change a rate or rule, approve a loan, release money, reconcile it. Enforce by user, not by role, because people hold two roles.
- Developers have no standing production access. Break-glass is time-boxed, approved, logged and reviewed the next working day.
- Review access quarterly, and monthly for payout, waiver and export rights. The business owner signs. Unreviewed access is switched off. Remove leavers the same day, DSA and agency users included.
- Bulk export of borrower data needs approval, a watermark or row cap, and an alert.
- Test these: maker approves through the API; checker is the maker's second account; a delegate approves their own request; an amount changes after approval.

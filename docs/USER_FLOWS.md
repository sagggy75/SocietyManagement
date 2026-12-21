# User Flows

## Status and conventions

The role responsibilities, resident financial visibility, six-month billing
cycle, configured expected monthly instalments, supported payment methods,
overpayment carry-forward, committee dashboard metrics, administrator full
financial access, administrator-only issued-dues editing and payment
correction/reversal, mismatch review, mandatory financial audit history, and
administrator-initiated manual reminders are confirmed product decisions. The
step-by-step flows below remain proposed where they depend on details that
have not yet been approved. See [OPEN_DECISIONS.md](./OPEN_DECISIONS.md)
before implementation.

## Administrator onboarding and financial management

**Goal:** Establish an administrator's access to the correct society, manage
society configuration and users, and fully oversee that society's financial
records.

**Confirmed financial capabilities; access setup requires approval**

1. The administrator gains access through a yet-to-be-defined account or
   invitation process.
2. The administrator is associated with the society they are authorised to
   manage.
3. The administrator reviews or enters the society configuration that the
   product team approves for MVP.
4. The administrator adds or manages users and their society/flat associations
   using the approved user-management actions.
5. The administrator can create, view, and edit maintenance dues and payment
   records within the administered society, including editing dues after
   issue.
6. The administrator can record payments, manage overpayment credits, review
   and approve/reconcile mismatched payment amounts, and correct or reverse
   incorrectly recorded payments. No other role can edit an issued due or
   correct/reverse a payment.
7. The administrator can manually initiate a payment reminder for a resident
   with outstanding dues or a scheduled instalment.
8. Every financial change is recorded in an audit history, including the
   actor, timestamp, action, and before/after values where applicable.

**Unresolved:** Who creates the first administrator, whether the administrator
creates a society or joins a pre-created society, which configuration fields
exist, how user identity and associations are verified, reminder delivery
channels, audit retention period and audit-history visibility. Hard deletion
of financial records has not been approved.

## Resident onboarding

**Goal:** Give a resident access to all dues and payment records for their
associated society and flat(s).

**Proposed flow — onboarding steps require approval; visibility is confirmed**

1. The resident obtains access through a yet-to-be-defined onboarding process.
2. The resident is associated with the correct society and flat(s).
3. The resident opens the society context and sees the society and flat
   information associated with them.
4. The resident opens maintenance dues and can view all dues for their
   associated flat(s), including pending and paid dues, scheduled instalments,
   outstanding balances, credits, and payment history.
5. The resident opens a six-month maintenance bill and sees the configured
   expected monthly instalment amount and its schedule.
6. The resident makes payment outside the app. The expected monthly amount is
   displayed as guidance, but the actual offline amount may differ. The app
   does not block the recording of a different amount; it flags the mismatch
   for administrator review and approval/reconciliation.
7. An authorised committee member or administrator records the actual amount
   received. The updated payment history and balance information are shown
   to the resident according to the approved mismatch status and allocation
   rules.

**Unresolved:** Whether residents are invited, self-register, or are added by
an administrator; how an association is verified; and whether a resident may
be associated with multiple societies or flats.

## Committee maintenance creation

**Goal:** Make a six-month maintenance bill available for the relevant
society/flat(s).

**Proposed flow — detailed bill fields and assignment rules require approval**

1. An authorised committee member opens maintenance-dues management for their
   society.
2. The member starts a new maintenance bill for a six-month billing cycle.
3. The member enters the bill information and selects the applicable flats
   using fields and applicability rules approved for MVP.
4. The configured expected monthly instalment amount and schedule for each
   applicable flat/bill are set as part of the bill setup. The amount is
   displayed as the expected payment; it does not hard-block recording an
   actual offline amount that differs from it.
5. The member reviews and issues the six-month bill using the approved issue
   workflow. Before issue, the member may manage the due. Once issued, the
   committee member cannot edit it; only a Society Administrator may edit an
   issued due.
6. The bill and expected instalment schedule appear to residents associated
   with the applicable flats.
7. The system tracks actual payments against the six-month bill, including
   expected monthly instalments, other actual offline amounts, and full
   settlement. Amount mismatches are flagged for administrator review.

**Unresolved:** Required bill fields, cycle dates, due dates, expected amount
configuration rules, flat selection rules, and the exact draft/issue workflow.

## Resident viewing dues and paying monthly

**Goal:** Let a resident find all dues and payment records relevant to their
associated flat(s), and understand the balance remaining on a six-month bill.

**Confirmed visibility and billing behaviour**

1. The resident opens the app and reaches their associated society and flat
   context.
2. The resident opens maintenance dues.
3. The app shows all dues applicable to the resident's associated flat(s),
   including pending and paid dues, scheduled instalments, outstanding
   balances, credits, and payment history.
4. The resident opens a six-month maintenance bill and sees its total,
   configured expected monthly instalment amount, instalment schedule, and
   payments recorded against it.
5. The expected monthly instalment is shown clearly. For example, if the
   configured expected amount is ₹2,000, the app displays ₹2,000 as the
   scheduled amount.
6. The resident makes payment outside the app. The actual amount received
   may differ from the expected instalment or full outstanding balance. The
   app must not hard-block recording the actual amount solely because it
   differs from the expected amount.
7. An authorised committee member or administrator records the actual amount
   received. If it differs from the expected instalment or full balance, the
   record is flagged for administrator review and approval/reconciliation.
8. The updated payment history and balance are shown to the resident based
   on the approved review/allocation status.
9. If recorded payments exceed the outstanding balance, the excess is
   carried forward as a credit and adjusted against the next maintenance
   cycle.

**Unresolved:** Instalment due dates, how the expected amount is calculated
when bill totals vary, how credits are displayed, the mismatch status and
allocation workflow, and how to recalculate a credit if the source payment is
later corrected or reversed.

## Committee recording payments

**Goal:** Record actual offline payments received, including expected monthly
instalments, different amounts, and full settlement, without processing a
payment.

**Confirmed payment methods:** Cash, bank transfer, UPI, and cheque.

**Proposed recording flow — detailed fields and mismatch review status require
approval**

1. An authorised committee member opens the relevant society's six-month bill
   or payment record.
2. The member selects the applicable flat and maintenance bill.
3. The member chooses the received payment method: cash, bank transfer, UPI,
   or cheque.
4. The member enters the actual amount received and the payment information
   required for MVP.
5. The app displays the configured monthly instalment or full outstanding
   balance as the expected amount. It must still allow the committee member
   to record the actual amount received when it differs from that expected
   amount; the amount mismatch alone must not block saving the payment record.
6. The member saves the actual payment record. If the amount differs from the
   expected instalment or full outstanding balance, the app flags it for
   administrator review and approval/reconciliation.
7. The administrator reviews the mismatch and approves/reconciles how the
   actual amount is allocated to the bill and balance. Exact status and
   balance-calculation behaviour remain to be defined.
8. If the recorded amount exceeds the outstanding balance, the excess is
   carried forward as a credit to be adjusted against the next maintenance
   cycle, subject to the approved reconciliation process.
9. The payment record and its review status are visible to authorised users;
   the resident can see the relevant information in the flat's payment
   history.

This flow represents record keeping only. It does not initiate a payment,
contact a payment gateway, or verify a transaction with a financial provider.

**Correction and reversal:** If a payment was recorded incorrectly, only the
Society Administrator may correct or reverse that payment. Committee members
cannot perform payment correction or reversal.

**Audit history:** Every payment entry and subsequent mismatch review,
approval, correction, reversal, or credit adjustment must be recorded in the
audit history.

## Committee collection dashboard

**Goal:** Let committee members monitor collection progress across flats in
their society.

**Confirmed dashboard metrics**

1. **Total dues:** Total amount due for the selected scope.
2. **Collected amount:** Amount recorded as received against dues.
3. **Pending amount:** Amount that remains outstanding.
4. **Flat-wise status:** Payment status for each applicable flat.

The dashboard must account for six-month billing, expected monthly
instalments, actual offline amount mismatches, administrator reconciliation,
and overpayment credits so that collected and pending amounts reflect the
approved calculation rules and do not double-count carried-forward amounts.

**Unresolved:** Exact calculation definitions, treatment of pending-review and
reversed records and carried-forward credits, default reporting period, and
whether users can select another period. No export or automatic reminder
feature is assumed.

## Administrator manual payment reminders

**Goal:** Let the administrator manually remind a resident about an
outstanding due or expected monthly instalment.

**Confirmed capability**

1. The administrator opens the relevant resident/flat or outstanding bill.
2. The administrator reviews the outstanding amount or expected scheduled
   instalment.
3. The administrator manually initiates a reminder.
4. The app sends the reminder using the delivery channel approved for MVP.

**Unresolved:** Delivery channel(s), message content/template, delivery
confirmation, and whether reminders can be sent individually only or to a
selected group. Reminders are manually initiated; automatic/scheduled
reminders are not included in the confirmed MVP scope.

## Administrator financial management

**Goal:** Give the society administrator full financial access within the
administered society.

**Confirmed permissions**

1. The administrator can view all dues, payment records, instalments,
   outstanding balances, credits, mismatch records, and collection information
   across the administered society.
2. The administrator can create and edit maintenance dues and their expected
   monthly instalment values/schedules, including editing dues after issue.
3. The administrator can create and record payment entries and edit payment
   record fields approved for normal editing. This is separate from a
   correction or reversal: both actions must preserve the original entry and
   remain traced in the audit history.
4. The administrator can review and approve/reconcile payment amount
   mismatches, including determining how the actual amount is allocated.
5. The administrator can correct or reverse an incorrectly recorded
   payment. This action is administrator-only.
6. The administrator can manage overpayment credits and manually send payment
   reminders to residents.
7. Every financial change is recorded in an audit history.
8. Hard deletion of financial records has not been approved.

**Unresolved:** Ordinary editable payment fields, detailed correction and
reversal workflows, treatment of a prior payment reversal after a credit has
been applied to a later cycle, reminder delivery channel, audit retention
period, and exact mismatch allocation and balance-calculation rules.

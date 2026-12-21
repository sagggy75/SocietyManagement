# MVP Scope

## Scope principle

The MVP is limited to digitally managing and tracking housing-society
maintenance dues and manually recorded offline payments in one native iOS app
serving multiple independent societies. It supports a six-month maintenance
billing cycle with a configured monthly instalment amount/schedule for each
applicable flat/bill. The configured amount is the expected monthly payment,
not a hard restriction on the actual amount that can be recorded for an
offline payment. A payment amount mismatch must be recordable and flagged for
administrator review rather than blocked.

## In scope

### Confirmed

- One application that supports multiple independent housing societies.
- Resident access to all dues and payment records for their associated
  flat(s), including pending dues, paid dues, scheduled instalments, credits,
  outstanding balances, and payment history.
- A six-month maintenance billing cycle.
- A configured expected monthly instalment amount and schedule for each
  applicable flat/bill. Residents may pay the expected instalment or settle
  the full outstanding balance. Actual offline payments may differ from the
  expected instalment or full balance; the app must allow the actual amount to
  be recorded and must not hard-block the record solely because it differs.
- Monthly instalments are payments against the six-month bill, not separate
  monthly bills by default.
- Committee creation/management of maintenance dues before issue and
  recording of payments received through cash, bank transfer, UPI, or cheque.
- After a maintenance due has been issued, only the Society Administrator
  may edit it. Committee members cannot edit issued dues.
- Recording the actual offline amount received, including an amount that does
  not match the expected monthly instalment or full outstanding balance.
  Such a mismatch is flagged for administrator review and
  approval/reconciliation; recording the actual receipt itself must not be
  blocked solely due to the mismatch.
- Carrying any amount received above the outstanding balance forward as a
  credit to be adjusted against the next maintenance cycle.
- A committee collection dashboard with these metrics:
  - Total dues.
  - Collected amount.
  - Pending amount.
  - Flat-wise payment status.
- Full financial access for a society administrator within the society they
  administer, including creating, viewing, and editing dues and payment
  records, recording payments, managing overpayment credits, reviewing and
  reconciling amount mismatches, and manually sending payment reminders.
- Administrator-only authority to edit issued dues and to correct or reverse
  an incorrectly recorded payment.
- Mandatory audit history for all financial changes, including due creation
  and edits, payment entries, mismatch reviews/approvals, corrections,
  reversals, and credit adjustments. At minimum, the audit history records
  the actor, timestamp, action, and before/after values where applicable.
- Manual payment reminders initiated by the society administrator for
  residents with outstanding dues or instalments.
- Payment tracking only; no payment is initiated or processed in the app.
- Native iOS client using SwiftUI and MVVM-C.
- Society-level data separation and role-appropriate access, consistent with
  the confirmed multi-society and role requirements.

### Details to define before implementation

These are product details needed to make the confirmed capabilities
implementable; they are not approval to add unrelated features:

- Six-month bill fields, cycle start/end dates, bill issue date, due date, and
  how the six expected monthly instalment due dates are represented.
- How the expected monthly instalment amount is configured for each flat/bill,
  whether amounts can differ by flat, and what happens if the total bill is
  not an exact multiple of the expected monthly amount.
- The detailed workflow and status for an offline payment amount mismatch:
  how the committee records the actual amount, how it is flagged, what the
  administrator reviews/approves, and when/how the amount is allocated to the
  bill balance. The app must not prevent recording the actual amount solely
  because it differs from the expected amount.
  Pending-reconciliation behavior must be stated as one design decision:
  whether the received amount is provisional or reflected in balances immediately.
  Use separate review and balance-calculation states rather than inferring one
  from the other.
- How dues are assigned to flats or residents.
- Payment-record fields, method-specific reference information, cheque
  handling, and evidence/confirmation expectations.
- How payments are allocated to the six-month bill and how unpaid,
  instalment-due, fully paid, overdue, and mismatch-review states are
  calculated.
- How an overpayment credit is displayed, carried forward, and applied to the
  next maintenance cycle, including the precise balance recalculation if the
  original payment is corrected or reversed after the credit has been applied.
- Audit-history retention period and any additional audit metadata beyond
  actor, timestamp, action, and before/after values where applicable. The
  requirement to maintain an audit history for all financial changes is
  confirmed. Society Administrator access to the complete history is confirmed;
  Resident and Committee access is not included.
- The exact society configuration and user-management actions available to
  administrators.
- Reminder delivery channel(s), message content/template, and delivery
  confirmation. Manual initiation by the administrator is confirmed;
  automatic or scheduled reminders are not included in the confirmed MVP
  scope.
- Collection dashboard calculation rules, reporting period, and any date
  filters required for the four confirmed metrics.
- The exact committee visibility boundaries for resident/flat details beyond
  the confirmed dues-management, payment-recording, and dashboard
  responsibilities.

See [OPEN_DECISIONS.md](./OPEN_DECISIONS.md) for the decisions to resolve.

## Out of scope

The following are explicitly excluded from the MVP:

- Visitor management.
- Complaint management.
- E-commerce or marketplace functionality.
- Online payments or payment gateway integration. Gateway integration is
  planned for a later release.
- AI features inside the resident app.
- Automatically scheduled payment reminders; the MVP reminder action is
  manually initiated by a society administrator.

Backend technology selection is also not part of this product scope document
and remains undecided.

## MVP success criteria

The MVP is ready for product acceptance when the approved requirements can be
demonstrated end to end:

1. The app can represent more than one independent society without exposing
   one society's information to unauthorised users of another.
2. A resident can view all dues and payment records, including scheduled
   instalments, paid dues, outstanding balances, credits, and payment history,
   for their associated flat(s).
3. The system supports a six-month maintenance bill with a configured
   expected monthly instalment amount/schedule. The expected amount is
   displayed clearly, but an actual offline amount that differs from it or
   from the full outstanding balance can still be recorded and flagged for
   administrator review; it is not hard-blocked.
4. An authorised committee member can record the actual cash, bank transfer,
   UPI, and cheque amounts received without an online transaction taking
   place. An administrator can also create/record payment entries.
5. An overpayment is carried forward as a credit and adjusted against the
   next maintenance cycle.
6. The committee dashboard displays total dues, collected amount, pending
   amount, and flat-wise payment status using approved calculation rules.
7. A society administrator can create, view, and edit financial records,
   record payments, manage credits, review/reconcile amount mismatches,
   correct or reverse incorrectly recorded payments, edit issued dues, and
   manually send reminders within the administered society.
8. Committee members cannot edit an issued maintenance due or correct/reverse
   payment records.
9. Every financial change is captured in an audit history with the actor,
   timestamp, action, and before/after values where applicable.
10. Financial balances and payment history remain consistent across monthly
    instalments, full payments, amount mismatches, overpayment credits, and
    administrator corrections or reversals.
11. No scheduled/automatic reminders or online payment processing occur in
    the MVP.

Numeric adoption, usability, performance, and data-quality targets have not
been provided. Product owners should approve measurable targets and acceptance
test data before launch; see [OPEN_DECISIONS.md](./OPEN_DECISIONS.md).

## Release boundary

Do not treat the “details to define” list as approval to add specific fields,
notifications, reports, exports, or other capabilities. Confirm those
decisions with product stakeholders before implementation. Do not select a
backend technology as part of this MVP specification.

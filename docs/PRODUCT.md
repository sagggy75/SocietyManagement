# Product

## Product vision

Provide one native iOS application that supports multiple independent housing
societies and helps each society manage maintenance dues and manually recorded
payments digitally.

## Problem statement

The MVP addresses the need for residents and society teams to access relevant
maintenance dues and payment records in one digital application. The current
processes, specific pain points, and existing tools used by societies have not
yet been established and require validation.

## Target users

### Resident

A person associated with a society and flat who needs to view all maintenance
dues and payment records for their associated flat(s), including pending dues,
paid dues, outstanding balances, credits, scheduled instalments, and payment
history. Maintenance is billed on a six-month cycle. Each applicable flat/bill
has a configured monthly instalment amount that is shown as the expected
monthly payment; a resident may also settle the full outstanding balance.
Payments take place outside the app. The app records the actual amount received,
even when it differs from the expected instalment or outstanding balance, and
flags the mismatch for administrator review rather than blocking the record.

### Society Committee

A committee member who creates and manages maintenance dues, records payments
received through supported offline methods, and monitors collection progress
across flats in their society. Committee members can record cash, bank
transfer, UPI, and cheque payments. They cannot edit a maintenance due after it
has been issued, and cannot correct or reverse payment records. Issued-dues
edits and payment corrections/reversals are reserved for the Society
Administrator.

### Society Administrator

A person responsible for society-related configuration and user management,
with full financial access within the society they administer. The
administrator can create, view, and edit dues and payment records; record
payments; manage maintenance credits; review and approve/reconcile payment
amount mismatches; correct or reverse incorrectly recorded payments; and
manually send payment reminders to residents. All financial changes must be
recorded in an audit history.

## Product objectives

### Confirmed objectives

- Support multiple independent housing societies in one application.
- Enable residents to view all dues and payment records for their associated
  flat(s), including pending dues, paid dues, outstanding balances, credits,
  scheduled instalments, and payment history.
- Use a six-month maintenance billing cycle.
- Show a configured monthly instalment amount and schedule for each applicable
  flat/bill. This is the expected monthly payment; residents may instead pay
  the full outstanding balance.
- Record payments that take place outside the app. The actual amount received
  may differ from the expected monthly instalment or full outstanding balance.
  The app must not hard-block recording because of an amount mismatch; it must
  flag the mismatch for administrator review and approval/reconciliation.
- Monthly instalments are recorded as payments against the six-month bill;
  they do not create separate monthly bills by default.
- Enable committee members to create/manage maintenance dues and record
  payments received by cash, bank transfer, UPI, or cheque.
- Allow committee members to create/manage dues before issue, but only a
  Society Administrator may edit a due after it has been issued.
- Allow committee members and administrators to record the actual amount
  received. An amount mismatch is flagged for administrator review; the app
  does not reject the payment record solely because the amount differs from
  the expected instalment or outstanding balance.
- Carry any amount received above the outstanding balance forward as a credit
  to be adjusted against the next maintenance cycle.
- Give committee members a collection dashboard showing total dues, collected
  amount, pending amount, and flat-wise payment status.
- Give society administrators full financial access within their administered
  society, including creating, viewing, and editing dues and payment records,
  recording payments, managing overpayment credits, reviewing/reconciling
  mismatches, and manually sending payment reminders.
- Restrict editing of an issued maintenance due, and correction or reversal
  of an incorrectly recorded payment, to the Society Administrator.
- Maintain an audit history for all financial changes, including who made the
  change, when it occurred, the action, and before/after values where
  applicable. The audit history must not be silently overwritten or deleted.
- Allow the Society Administrator to manually send payment reminders to
  residents with outstanding dues or instalments. Reminder delivery channel
  and content remain to be defined. Scheduled/automatic reminders are not
  included in the confirmed MVP scope.
- Support payment tracking only in the MVP. The application does not collect
  money or process online transactions; online payment gateway integration is
  planned for a later release.
- Deliver a native iOS application using SwiftUI and MVVM-C.

### Success outcomes to validate

- Each user can access only the society and flat information they are
  authorised to see.
- Society teams can create maintenance dues and manually record the actual
  amounts received using the supported methods.
- Residents can find all dues and payment records for their associated
  flat(s), including outstanding balances and payment history.
- The configured monthly instalment amount and schedule are clearly shown as
  the expected payment. A different actual offline amount can still be
  recorded; it is flagged for administrator review rather than blocked.
- An overpayment is carried forward and adjusted against the next maintenance
  cycle without being counted twice.
- Committee members can monitor collection progress using the four confirmed
  dashboard metrics.
- Administrators can manage financial records, reconcile amount mismatches,
  correct or reverse payments, manage credits, and manually send payment
  reminders within their society.
- All financial changes are traceable through the audit history.

The measurement method and numeric targets for these outcomes are open
decisions; see [OPEN_DECISIONS.md](./OPEN_DECISIONS.md).

## Main functionality

The following describes confirmed product capabilities, not a complete screen
or data specification:

- **Society and flat context:** Show residents the society and flat
  information associated with them. Society-selection and flat-assignment
  flows are not yet defined.
- **Six-month maintenance billing:** Maintenance is billed for a six-month
  cycle. Each applicable flat/bill has a configured monthly instalment amount
  and schedule, shown as the expected monthly payment. A resident may pay the
  expected instalment, another amount offline, or the full outstanding
  balance. Actual offline amounts are recorded as received; a mismatch is
  flagged for administrator review rather than blocked. The app tracks the
  six-month bill total, scheduled instalments, payments recorded against it,
  and remaining balance. Exact due dates and schedule configuration remain to
  be defined.
- **Payment records:** Committee members can record payments received by cash,
  bank transfer, UPI, or cheque. Administrators can also create and record
  payment entries. The app records the actual amount received and does not
  initiate or process transactions. Detailed payment fields and cheque
  handling remain to be defined.
- **Payment amount mismatch handling:** The expected monthly instalment remains
  configured for the flat/bill. If the actual offline amount differs from the
  expected instalment or full outstanding balance, the app must allow the
  actual payment record to be saved and flag it for administrator review and
  approval/reconciliation. The app must not hard-block the record solely due
  to the mismatch. The detailed review status and balance-allocation rules
  remain to be defined.
- **Overpayment credit:** If recorded payments exceed the amount outstanding
  for a maintenance cycle, the excess is carried forward as a credit and
  adjusted against the next maintenance cycle. The exact presentation and
  reversal/recalculation sequence remain to be defined.
- **Resident payment visibility:** Allow residents to see all dues and
  payment records associated with their flat(s), including pending and paid
  dues, outstanding balances, credits, scheduled instalments, and payment
  history.
- **Committee collection dashboard:** Show total dues, collected amount,
  pending amount, and flat-wise payment status for the committee's society.
  Calculation rules and time-period definitions remain to be defined.
- **Administrator financial management:** Allow the society administrator
  to create, view, and edit dues and payment records within the administered
  society; record payments; review/reconcile amount mismatches; correct or
  reverse incorrectly recorded payments; manage overpayment credits; and
  manually send payment reminders. Hard deletion of financial records has
  not been approved.
- **Issued-dues editing:** Committee members may create/manage dues before
  issue. After a due has been issued, only the Society Administrator may edit
  it. An audit entry is required for every financial change.
- **Financial audit history:** Record all financial changes, including due
  creation and edits, payment entries, mismatch review/approval, corrections,
  reversals, and credit adjustments. Exact audit retention and any additional
  metadata remain to be defined.
- **Manual reminders:** The administrator can manually initiate a reminder
  for a resident with an outstanding due or scheduled instalment. Delivery
  channel, message template, and delivery confirmation are still to be
  defined. Automatic/scheduled reminders are not included in the confirmed
  MVP scope.
- **Society configuration and users:** Allow society administrators to
  manage society-related configuration and users. The exact configuration
  and user lifecycle actions are pending decisions.
- **Access by role and society:** Keep society information separated and
  expose only information a user is authorised to access. The detailed
  permission model requires approval.

## Product boundaries

The MVP is a maintenance dues and payment-tracking product. It does not include
visitor management, complaint management, e-commerce or marketplace
functionality, online payments, or AI features inside the resident app.
AI is used as a development assistant, not as a resident-facing product
feature. Automated/scheduled payment reminders are not included in the
confirmed MVP scope; the confirmed reminder action is manually initiated by
the Society Administrator.

## Platform and architecture

The confirmed client direction is a native iOS app built with SwiftUI and
MVVM-C. Backend technology has not been selected and is intentionally not
specified here.

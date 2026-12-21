# Open Decisions

## Purpose

Track product questions and assumptions that must be resolved to make the
maintenance-tracking MVP implementable. Confirmed product decisions are
listed first so they are not accidentally reopened. Remaining questions are
grouped by when they are needed.

## Confirmed product decisions

The following decisions have been explicitly confirmed by the product owner:

1. **Multi-society app:** One application supports multiple independent
   housing societies.
2. **Roles:** The three roles are Resident, Society Committee, and Society
   Administrator.
3. **Resident visibility:** Residents can view all dues and payment records
   for their associated flat(s), including pending dues, paid dues, scheduled
   instalments, outstanding balances, credits, and payment history.
4. **Billing cycle:** Maintenance is billed on a six-month cycle.
5. **Expected monthly instalment:** Each applicable flat/bill has a configured
   monthly instalment amount and schedule. This is the expected monthly
   payment shown to the resident.
6. **Full settlement:** A resident may pay the full outstanding balance
   instead of following the monthly instalment schedule.
7. **Offline amount flexibility:** Payments take place outside the app, so
   the actual amount received can differ from the expected monthly instalment
   or the full outstanding balance. The app must not hard-block recording the
   actual amount solely because it differs from the expected amount. The
   actual amount must be saved and flagged for administrator review and
   approval/reconciliation. This is flexibility in recording real offline
   receipts; it does not change the configured expected instalment amount.
8. **Monthly payment model:** Monthly instalments are payments against the
   six-month bill, not separate monthly bills by default.
9. **Supported payment methods:** Committee members and administrators can
   record payments received through cash, bank transfer, UPI, and cheque.
10. **Payment tracking only:** Payments take place outside the app; the MVP
    records actual amounts received but does not initiate or process them
    online.
11. **Overpayment handling:** Any amount received above the outstanding
    balance is carried forward as a credit to be adjusted against the next
    maintenance cycle.
12. **Committee dashboard:** The committee dashboard includes total dues,
    collected amount, pending amount, and flat-wise payment status.
13. **Administrator full financial access:** Within the society they
    administer, the administrator can create, view, and edit dues and payment
    records, record payments, manage overpayment credits, review and
    approve/reconcile amount mismatches, edit issued dues, and manually send
    payment reminders.
14. **Issued-dues editing:** Committee members may create/manage dues before
    issue, but cannot edit a due after it has been issued. Only the Society
    Administrator may edit an issued due.
15. **Payment correction and reversal:** Only the society administrator may
    correct or reverse an incorrectly recorded payment. Committee members
    cannot perform payment correction or reversal.
16. **Audit history:** A mandatory audit history must be maintained for all
    financial changes, including due creation and edits, payment entries,
    mismatch review/approval, corrections, reversals, and credit adjustments.
    At minimum, entries capture the actor, timestamp, action, and before/after
    values where applicable.
17. **Manual reminders:** The administrator can manually initiate payment
    reminders for residents with outstanding dues or scheduled instalments.
    Automatic/scheduled reminders are not included in the confirmed MVP scope.
18. **Platform and architecture direction:** The client is a native iOS
    application using SwiftUI and MVVM-C. Backend technology remains
    undecided.

Other confirmed product boundaries remain:

- Visitor management, complaint management, e-commerce/marketplace
  functionality, online payments, and AI features inside the resident app
  are not part of the MVP.
- AI is a development assistant, not a resident-app feature.
- Hard deletion of financial records has not been approved.

## Documentation guardrails

- A mismatch is a recordable payment condition plus an administrator-review
  state. It is not a reason to reject or silently normalize the actual amount.
- `Edit`, `correction`, and `reversal` must remain distinct in data and UI.
  Preserve original records and audit history; do not implement hard deletion.
- A credit is a financial ledger outcome, not a second collection. Credits
  may reduce a later cycle's outstanding amount but must not be counted again
  as collected cash.
- Cheques, mismatch-pending records, reversals, and credits must have explicit
  balance and dashboard treatments before release calculations are implemented.

## Must resolve before database design

1. **Initial administrator:** Who creates or authorizes the first
   administrator for a society?
2. **Society setup:** Does an administrator create a society, join a
   pre-created society, or use another approved process?
3. **Account access:** What is the approved account creation and sign-in
   process for each role?
4. **Resident association:** Are residents invited, added by an administrator,
   or permitted to self-register? How is association with a society and flat
   verified?
5. **Membership cardinality:** Can one user belong to multiple societies,
   multiple flats, or both?
6. **Society configuration:** Which society-related settings are required for
   the MVP, and which role can change each setting?
7. **Six-month bill details:** What fields are required for a bill, including
   cycle start/end dates, issue date, and overall due date?
8. **Expected instalment setup:** How is the expected monthly amount
   configured for each flat/bill? Can the amount differ by flat? What happens
   if the six-month bill total is not an exact multiple of the expected
   monthly amount?
9. **Instalment schedule:** What are the six monthly due dates, grace-period
   rules (if any), and the date on which an instalment becomes overdue?
10. **Payment fields:** What information must be entered when recording an
    actual payment? Consider payment date, actual amount received,
    method-specific reference information, notes, and evidence requirements.
11. **Mismatch workflow:** Define the exact status and review workflow when
    the actual offline amount differs from the expected instalment or full
    outstanding balance. The confirmed rule is that the app must allow the
    actual amount to be saved without a hard block and flag it for
    administrator review/approval. Define what the committee member sees,
    what the administrator must approve/reconcile, and whether the amount is
    provisionally reflected in balances while awaiting review.
12. **Cheque handling:** At what point is a cheque payment treated as
    received for balance calculations: when recorded or after clearance?
13. **Credit representation:** How is an overpayment credit displayed and
    applied to the next maintenance cycle? Is it automatically applied to
    reduce the next cycle's amount due? How are multiple credits handled?
14. **Credit correction:** If a payment that created a carried-forward credit
    is later corrected or reversed after the credit has been applied to a
    later cycle, the administrator must be able to reconcile the impact.
    Define the exact adjustment sequence and whether the later cycle can
    show a newly outstanding amount.
15. **Manual record evidence:** What evidence or confirmation, if any, is
    needed before a committee member or administrator records a payment?
    The MVP does not verify transactions through a payment provider.

## Must resolve before UI implementation

16. **Role assignment:** Who assigns roles, and can a user hold multiple
    roles? If multiple roles are allowed, how are permissions combined?
17. **Administrator user-management authority:** Which user lifecycle actions
    are included: adding/inviting, changing role or flat association,
    deactivating, or removing a user?
18. **Committee visibility:** Which individual resident and flat details may
    committee members see while managing dues, recording payments, and using
    the collection dashboard?
19. **Reminder delivery:** Which delivery channel(s) will be used for
    administrator-initiated manual reminders (for example, in-app, push,
    SMS, WhatsApp, or email)? Define template/content and delivery status.
    Do not implement automatic/scheduled reminders in the MVP.
20. **Reminder recipients:** Can an administrator send reminders one
    resident at a time only, or select a group of residents with outstanding
    dues?
21. **Audit-history retention and metadata:** The Society Administrator has
    complete financial audit-history access within the administered society.
    Residents and Society Committee members do not have complete audit-history
    access. The retention period and additional metadata still need approval.
22. **Audit tamper-evidence and metadata:** Confirm whether audit entries need
    additional metadata beyond actor, timestamp, action, and before/after
    values where applicable. The audit history must remain tamper-evident and
    must not be silently overwritten or deleted.
23. **Resident credit display:** Where should residents see the credit that
    will be adjusted against the next maintenance cycle?
24. **Cross-society access:** Confirm membership and administration rules
    that ensure a user cannot access another society by default.
25. **Resident history presentation:** What historical date range and
    retention/presentation rules apply to dues, payments, and reversals?

## Must resolve before MVP release

26. **Collection calculations:** Define exact calculation rules for total
    dues, collected amount, pending amount, flat-wise payment status, and
    carry-forward credits. Ensure credits are not counted as new collections
    or double-counted when applied to the next cycle.
27. **Collection reporting period:** Define the default time scope for the
    committee dashboard and whether a period selector or filters are required.
    The four dashboard metrics themselves are confirmed.
28. **Mismatch and balance calculations:** Define how a payment awaiting
    administrator review appears in resident history, collected totals,
    pending balances, and committee dashboards. Define how approval,
    rejection, or reconciliation updates those values. The exact approval
    outcome options remain to be designed.
29. **Correction/reversal calculation rules:** Define how a correction or
    reversal changes bill balances, collection metrics, resident history, and
    an existing carry-forward credit. The Society Administrator is the only
    role authorised to make the correction/reversal.
30. **MVP acceptance targets:** What numeric targets should be set for
    onboarding completion, dues/payment record accuracy, usability, and
    release acceptance? No thresholds have been supplied.
31. **Test data and scenarios:** Which representative society, flat, bill,
    and payment cases should be used to approve the end-to-end flows? Include
    an expected monthly instalment, a different actual offline receipt,
    full settlement, overpayment, credit applied to the next cycle, an amount
    mismatch awaiting review, and administrator correction/reversal.

## UX decisions to resolve

These questions affect screen labels and interaction behavior but do not change
confirmed MVP scope:

32. **Resident society and flat switching:** Society switching is permitted
    only if the account belongs to multiple authorised societies. Flat switching
    is permitted only if the resident has multiple approved flat associations.
33. **Role switching:** Role switching is permitted only if the account holds
    multiple authorised roles for the current society. It must not grant
    permissions from another society or membership.
34. **Mismatch presentation:** Before UI implementation, define whether a saved
    mismatch is described as "pending review," "awaiting reconciliation," or
    another approved state, and whether it is shown in resident history.
35. **Resident mismatch balances:** Define whether an actual payment awaiting
    review is provisional or reflected immediately in resident balances and
    dashboard totals.
36. **Payment mismatch outcomes:** Define approval and reconciliation outcome
    labels, including whether mismatch records may be rejected or only
    reconciled/approved.
37. **Cheque state labels:** Define whether a cheque appears as recorded,
    received, cleared or bounced, and which state affects balances.
38. **Credit presentation:** Confirm whether resident and staff users see
    available credit separately from outstanding balance and whether it can
    be partially applied.
39. **Correction and reversal UI:** Confirm whether ordinary editing and
    correction are separate controls everywhere, and whether the same reverse
    confirmation applies to records with an existing credit.
40. **Reminder UI:** Confirm the delivery channel, template, confirmation text,
    individual/group recipients and whether delivery status is visible.
41. **Audit UI:** Confirm which filters or search controls are included for
    the administrator-only complete financial audit history. The admin-only
    access decision is confirmed.
42. **Society onboarding:** Confirm how sign-in, society association and role
    assignment lead to the first usable dashboard.
43. **Empty and access states:** Confirm whether a user with no society or flat
    sees an account-pending screen or a support/contact state.

## Technical boundary

- **Backend technology:** Not selected. Keep backend choices out of product
  decisions until the appropriate technical decision process.
- **iOS implementation direction:** Native iOS, SwiftUI, and MVVM-C are
  confirmed. Detailed technical design is outside the scope of these product
  documents.

## Risks and assumptions

- **Unauthorised cross-society access:** A multi-society app must keep each
  society's information isolated. Membership and role boundaries need to be
  defined and tested before release.
- **Incorrect resident-to-flat association:** If identity or flat association
  is incorrect, a resident may see another household's information. The
  onboarding and verification approach is undecided.
- **Expected instalment clarity:** The configured monthly amount and due dates
  must be clear for each flat/bill. The expected schedule should not be
  confused with a hard block on recording actual offline amounts.
- **Offline amount mismatch:** Because payment occurs outside the app, a
  resident may transfer an amount different from the expected instalment.
  The app must preserve the actual amount received and flag the mismatch for
  administrator review rather than blocking the record. The reconciliation
  process must preserve financial accuracy.
- **Partial-payment calculation errors:** Different actual offline amounts
  against one six-month bill require consistent balance calculations.
- **Overpayment credit errors:** Credits must be carried forward and applied
  to the next cycle once, without being lost or counted twice.
- **Administrator financial changes:** All financial changes must generate
  audit entries. Administrator edits and corrections/reversals must update
  balances consistently.
- **Issued-dues control:** Committee members must not edit an issued due;
  administrator edits must be auditable.
- **Manual reminder delivery:** Manual reminder capability is confirmed,
  but the delivery channel and delivery status are not yet selected.
- **Unclear role overlap:** Multiple society memberships or roles could create
  unintended access if permission precedence is not decided.
- **Unmeasured success:** MVP acceptance cannot be measured consistently
  until owners agree on targets and test scenarios.
- **Workflow proposals are not scope approval:** The flows in
  [USER_FLOWS.md](./USER_FLOWS.md) describe confirmed capabilities and
  proposed steps; they do not confirm unlisted fields, actions, or features.

## Explicitly confirmed boundaries

- One application supports multiple independent housing societies.
- Maintenance is billed on a six-month cycle with a configured expected
  monthly instalment amount/schedule or full payment allowed. An actual
  offline amount that differs from the expected amount can still be recorded
  and is flagged for administrator review; amount mismatch alone must not
  block recording.
- Overpayments are carried forward as credit to the next maintenance cycle.
- The Society Administrator has full financial access, can view the complete
  financial audit history, edit issued dues, reconcile mismatches, and manually
  send payment reminders; payment
  correction/reversal is administrator-only.
- Committee members can manage dues before issue and record actual offline
  payments, but cannot edit issued dues or correct/reverse payments.
- All financial changes must be captured in an audit history.
- The Society Administrator can view the complete financial audit history;
  Residents and Society Committee members cannot access it.
- MVP payment functionality is tracking only; online payment gateway
  integration is for a later release.
- Automatic/scheduled reminders, visitor management, complaint management,
  e-commerce/marketplace functionality, online payments, and AI features
  inside the resident app are not part of the MVP.
- AI is a development assistant, not a resident-app feature.

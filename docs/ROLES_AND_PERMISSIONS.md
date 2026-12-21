# Roles and Permissions

## Purpose and status

This document separates confirmed role capabilities from permissions that
still need product detail. Residents can view all dues and payment records for
their associated flat(s). Committee members can create/manage dues before
issue, record offline payments, and view the committee collection dashboard,
but cannot edit issued dues or correct/reverse payments. The Society
Administrator has full financial access within the administered society,
including editing issued dues, reviewing/reconciling mismatched payment
amounts, managing credits, and manually sending reminders. An audit history
for all financial changes is mandatory.

## Role definitions

| Role | Confirmed responsibility and visibility |
| --- | --- |
| Resident | View all dues and payment records for their associated flat(s), including pending dues, paid dues, scheduled instalments, outstanding balances, credits, and payment history. The configured monthly instalment is the expected amount; payments take place outside the app, and actual offline amounts may differ and be recorded for administrator review. |
| Society Committee | Create/manage maintenance dues before issue; record cash, bank transfer, UPI, and cheque payments at the actual amount received; and view the committee collection dashboard. Cannot edit an issued due or correct/reverse a payment. An offline amount mismatch can be recorded and is flagged for administrator review. |
| Society Administrator | Full financial access within the administered society: create, view, and edit dues and payment records; edit issued dues; record payments; manage overpayment credits; review and approve/reconcile amount mismatches; manually send payment reminders; correct or reverse incorrectly recorded payments; and view the complete financial audit history. All financial changes are captured in the audit history. |

## Access boundaries

### Confirmed boundaries

- The application serves multiple independent societies.
- Users must be limited to information they are authorised to access.
- Residents can see all dues and payment records for the flat(s) associated
  with them, including pending and paid dues, scheduled instalments,
  outstanding balances, credits, and payment history.
- Committee collection metrics include flat-wise payment status for the
  committee's society.
- A society administrator has full financial access within the society they
  administer, including creating, viewing, and editing dues and payment
  records, recording payments, managing credits, reviewing/reconciling amount
  mismatches, and manually sending reminders.
- Only a society administrator may edit a maintenance due after it has been
  issued.
- Only a society administrator may correct or reverse an incorrectly
  recorded payment.
- All financial changes must be captured in an audit history.
- The Society Administrator can view the complete financial audit history within the society they administer.
- Residents cannot access the complete financial audit history.
- Society Committee members cannot access the complete financial audit history.
- Society data must remain isolated.
- `Edit`, `correct`, and `reverse` are distinct financial concepts that must not be treated as interchangeable. The exact editable fields and correction/reversal workflow are pending product approval, but any financial correction or reversal remains administrator-only.
- A mismatch is a payment-amount review condition, not permission to bypass the role model. Committee members may record the actual received amount and create the mismatch flag; only the administrator may approve or reconcile it.
- The maintenance billing cycle is six months. Each applicable flat/bill has
  a configured monthly instalment amount/schedule shown as the expected
  payment. A resident may pay that expected amount or the full outstanding
  balance; actual offline amounts can differ and must still be recordable.
- An amount mismatch is flagged for administrator review and
  approval/reconciliation; the app must not hard-block recording solely
  because the actual amount differs from the expected instalment or full
  outstanding balance.
- Any amount received above the outstanding balance is carried forward as a
  credit to be adjusted against the next maintenance cycle.
- Reminders in the MVP are manually initiated by the administrator. Automated
  or scheduled reminders are not included in the confirmed MVP scope.

### Recommended least-privilege implementation boundaries

- A resident may view only the society, flat, dues, payment records, and
  credit information associated with that resident's approved flat
  association(s).
- A committee member's dues-management, payment-recording, and dashboard
  access is limited to the society where that member has the committee role.
- Committee member access to resident and flat information must be limited to
  operational needs for dues management, payment recording and the collection
  dashboard. Personal or financial details beyond those needs must not be
  exposed.
- Committee members may create/manage dues before issue, but cannot edit a
  due after it has been issued. Issued-dues edits are administrator-only.
- Committee members can record actual offline payments, including an amount
  that differs from the expected instalment or outstanding balance. The
  mismatch is flagged for administrator review; the payment record itself
  must not be rejected solely due to the amount mismatch.
- Committee members cannot correct or reverse payment records; these actions
  are administrator-only.
- An administrator's configuration, user-management, and financial access is
  limited to the society they administer.
- Manual payment reminders are initiated by the administrator. No reminder
  permission for committee members has been confirmed.
- No role may access another society's data merely because it exists in the
  same app.
- Do not implement hard deletion of financial records unless separately
  approved. Administrator correction/reversal should preserve financial
  traceability rather than silently removing history.
- Every financial change, regardless of which authorised role made it, must
  produce an audit entry. Audit entries should capture actor, timestamp,
  action, and before/after values where applicable.

A user's association with multiple societies, multiple flats, or multiple
roles is not yet defined. Do not assume that one role or society association
grants access to another.

## Permission matrix

Legend: **Confirmed** means explicitly selected as a product requirement;
**Recommended** means a security-oriented implementation recommendation;
**Pending** means the available requirements do not establish the permission.

| Capability | Resident | Society Committee | Society Administrator |
| --- | --- | --- | --- |
| View own relevant society and flat information | Confirmed: associated flat(s) | Recommended: within assigned society | Confirmed: within administered society |
| View dues for associated flat(s) | Confirmed: all dues for associated flat(s) | Confirmed: dues needed for society management; detailed visibility rules pending | Confirmed: all financial information within administered society |
| View payment records for associated flat(s) | Confirmed: all records, including pending/paid history | Confirmed: payment records needed for society management; detailed visibility rules pending | Confirmed: all individual payment records within administered society |
| Create maintenance dues | No resident permission confirmed | Confirmed: may create/manage before issue | Confirmed: yes |
| Edit draft/unissued maintenance dues | No | Confirmed: within dues-management responsibility | Confirmed: yes |
| Edit issued maintenance dues | No | No: administrator-only | Confirmed: yes |
| Record offline payments | No in-app payment initiation/recording by residents | Confirmed: cash, bank transfer, UPI, and cheque; actual amount must be recordable | Confirmed: yes, full financial access |
| Record an amount mismatch | No resident-side payment entry | Confirmed: record actual amount; flagged for administrator review | Confirmed: may record and review/reconcile |
| View/edit payment records | No | View/record for society management; editing existing records beyond new entries is not allowed unless separately authorised | Confirmed: yes |
| Correct or reverse an incorrectly recorded payment | No | No: administrator-only | Confirmed: only this role may correct or reverse |
| Review/approve/reconcile amount mismatch | No | No: administrator review required | Confirmed: yes |
| Manage overpayment credits | View own flat's credit | Operational visibility within assigned society; editing authority pending | Confirmed: yes |
| Manually send payment reminders | No | Not confirmed | Confirmed: yes |
| View complete financial audit history | No | No | Confirmed: complete history within administered society |
| Hard-delete financial records | No | Not approved | Not approved |
| View committee collection dashboard | No | Confirmed: total dues, collected amount, pending amount, and flat-wise status | Financial visibility is confirmed; administrator use of the same dashboard is a UI decision |
| Manage society configuration | No | Pending | Confirmed: within administered society; exact settings pending |
| Manage users and society associations | No | Pending | Confirmed: within administered society; exact actions pending |
| Access data for another society | No, subject to approved membership | No, subject to approved membership | No, subject to approved administration scope |

## Payment editing and correction terminology

The requirements distinguish ordinary payment record management from financial
correction and reversal. Until the exact workflow is approved:

- **Payment entry:** A new manually recorded offline payment.
- **Payment edit:** A change to editable record fields. The exact fields and
  whether the action is permitted in a settled or reconciled record remain
  pending. A silent replacement of original financial values is not approved.
- **Payment correction:** A traced change that adjusts incorrect financial or
  allocation information while retaining the original entry and audit history.
  Only a Society Administrator may perform this action.
- **Payment reversal:** A traced action that negates or releases the effect of
  an incorrectly recorded payment while retaining the original entry. Only a
  Society Administrator may perform this action.

Implementations must not use a generic edit action to bypass correction,
reversal, approval, or audit requirements. Hard deletion is not approved.

## Billing and payment rules

### Confirmed

- The maintenance billing cycle is six months.
- Each applicable flat/bill has a configured expected monthly instalment
  amount and schedule. The expected amount is displayed to the resident; it
  is not a hard validation rule for the amount actually received offline.
- A resident may pay the expected monthly instalment or the full outstanding
  balance. Actual offline payments that differ from either amount must still
  be recordable and flagged for administrator review and
  approval/reconciliation.
- Monthly instalments are recorded against the six-month bill and do not
  create separate monthly bills by default.
- Committee members can record received payments through cash, bank
  transfer, UPI, or cheque.
- Administrators can also create and record payment entries.
- Any amount received above the outstanding balance becomes a credit to be
  adjusted against the next maintenance cycle.
- Residents can see all dues and payment records for their associated flat(s).
- Administrators can create, view, and edit financial records, manage credits,
  reconcile amount mismatches, and manually send payment reminders within
  their society.
- Only administrators can edit issued dues or correct/reverse incorrectly
  recorded payments.
- All financial changes must be recorded in an audit history.
- Payment tracking is manual; the app does not process online transactions.
- The MVP reminder action is manually initiated by an administrator; no
  automatic/scheduled reminder service is included.

### Still to define

- Exact six-month billing dates, six monthly instalment due dates, and how
  the expected amount is configured for each flat/bill.
- What happens if the six-month bill total is not an exact multiple of the
  expected monthly amount.
- Detailed mismatch workflow: how a mismatch is flagged, the administrator's
  approval/reconciliation actions, and when/how the amount is allocated in
  the balance calculations. The actual amount must be recordable without a
  hard block.
- Required payment fields and any method-specific reference/evidence
  information.
- Treatment of cheque payments before or after clearance.
- How overpayment credit is displayed and applied to the next cycle, and how
  balances are recalculated if the original payment is corrected or reversed.
- Reminder delivery channel(s), message template/content, and delivery
  confirmation.
- Audit-history retention period and any additional metadata beyond actor,
  timestamp, action, and before/after values where applicable. Administrator
  access to the complete financial audit history is confirmed; Resident and
  Committee access is not included.
- Exact calculation rules for dashboard metrics and treatment of credits,
  mismatches, and reversed records.

## Assumptions and security decisions still needed

1. **Society scoping:** Each staff role is scoped to its associated society.
2. **Resident scoping:** A resident sees only the flat(s) explicitly
   associated with them, rather than all flats in a society.
3. **Committee visibility:** The dashboard includes flat-wise payment status
   across the committee's society. Access to resident personal information and
   individual payment fields must remain limited to operational needs for
   approved dues management, payment recording and collection monitoring.
4. **Administrator authority:** Administrator financial creation, viewing,
   editing, payment recording, credit management, mismatch reconciliation,
   manual reminders, issued-dues editing, and administrator-only
   correction/reversal are confirmed. Hard deletion is not approved.
5. **No cross-society privilege inheritance:** Having an account or role in
   one society does not grant access to another society.
6. **Role assignment and membership changes:** The administrator's authority
   to assign roles, invite users, deactivate users, and associate users with
   flats requires confirmation.
7. **Multiple memberships and roles:** Whether accounts may belong to multiple
   societies/flats or hold multiple roles, and how permissions combine,
   requires confirmation.

Until the pending items are approved, use this document to guide product
discussion, not as a complete authorization contract.

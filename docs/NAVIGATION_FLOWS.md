# Navigation Flows

## Navigation principles

1. Use one signed-in application with society-scoped and role-scoped content.
2. Do not show society switching unless the account belongs to multiple authorised societies.
3. Do not show role switching unless the account holds multiple authorised roles.
4. Role switching and society switching must never combine memberships or infer permissions.
5. The app must not include a role or society that the account cannot access.
6. Resident, committee and administrator information remain separate in navigation and content.
7. Keep the UI practical for mobile use: short lists, clear labels, bottom tabs for primary areas and focused modal or pushed flows for financial actions.

## Login and access flow

```text
App Launch
  -> Existing valid session?
      -> Yes -> Verify account, society and role access
      -> No  -> Sign In

Sign In
  -> Valid account and approved access
      -> One society -> Enter current society context
      -> Multiple societies -> Show Society Selection
  -> Account exists without approved access -> Account Access Pending
  -> Invalid credentials -> Field error / retry

Society Selection
  -> Select authorised society
  -> Check authorised roles for that society
      -> One role -> Enter role navigation
      -> Multiple roles -> Show Role Selection

Role Selection
  -> Resident -> Resident navigation
  -> Committee -> Committee navigation
  -> Administrator -> Administrator navigation
```

Role switching and society switching remain separate. A user with multiple roles in one society sees role switching but no society switcher unless multiple societies are also authorised. The reverse is also possible.

## Role-based navigation

### Resident

```text
Bottom tabs
  1. Home
  2. Maintenance
  3. Payments
  4. Profile
```

Primary routes:

- Home -> Resident Dashboard
- Maintenance -> Maintenance Bills -> Maintenance Detail -> Instalment Detail
- Payments -> Payment History -> Payment Detail
- Profile -> Account / Society / Flat Context -> approved society/role switchers

The resident cannot open payment recording, mismatch reconciliation, dues editing, reminders or audit history routes.

### Society Committee

```text
Bottom tabs
  1. Dashboard
  2. Maintenance
  3. Payments
  4. Profile
```

Primary routes:

- Dashboard -> Committee Dashboard -> Flat Collection Status
- Maintenance -> Maintenance Due List -> Create/Draft/Issued Due Detail
- Payments -> Record Payment or Payment History -> Payment Detail
- Profile -> Account / Society / authorised Role Context

Committee routes hide issued-due edit controls and correction/reversal controls.

### Society Administrator

```text
Bottom tabs
  1. Dashboard
  2. Maintenance
  3. Payments
  4. More
```

Primary routes:

- Dashboard -> Administrator Dashboard -> mismatch queue, credits, reminders or audit history
- Maintenance -> Maintenance Due Management -> Due Editor/Detail
- Payments -> Payment and Collection List -> Record Payment or Payment Detail
- More -> Credits, Mismatches, Reminders, Audit History, Society Configuration, User/Association Management

The administrator can access only societies where the administration role is authorised.

## Core screen transitions

### Society and role context

```text
Profile / Account
  -> Show Society context
      -> If multiple societies: open Society Selection
      -> If one society: display it without switch control
  -> Show Role context
      -> If multiple roles in current society: open Role Selection
      -> If one role: display it without switch control
```

Changing society or role returns to the appropriate dashboard and clears stale financial screen context.

### Resident maintenance flow

```text
Resident Dashboard
  -> Maintenance Bills
  -> Maintenance Detail
  -> Instalment Detail or Payment History
  -> Payment Detail
```

The resident can view but cannot record an offline payment. The app may show an external-payment instruction only where approved; it must not imply transaction processing.

### Committee due flow

```text
Committee Dashboard
  -> Maintenance Due List
  -> Create Maintenance Due
  -> Enter bill and applicable-flat details
  -> Review draft
  -> Save draft or Issue
  -> Issued Due Detail
```

After issue, the committee sees no edit action. It can record payments and view the society-authorised status.

### Committee payment flow

```text
Committee Dashboard or Issued Due Detail
  -> Record Payment
  -> Select flat and bill
  -> Select Cash / Bank Transfer / UPI / Cheque
  -> Enter actual amount and approved fields
  -> Review confirmation
  -> Save
  -> Payment Success
      -> Open Payment Detail
      -> Record Another
      -> Return
```

If the amount differs from the expected instalment or full outstanding balance, save remains available and the record shows an administrator-review mismatch state. The member cannot reconcile or reverse the record.

### Administrator mismatch flow

```text
Administrator Dashboard
  -> Mismatch Review Queue
  -> Mismatch Review Detail
  -> Compare expected / actual / allocation
  -> Use approved reconciliation action
  -> Confirm
  -> Result + Audit Entry
```

The mismatch outcome and its balance effect remain consistent with approved financial rules.

### Administrator correction/reversal flow

```text
Payment Detail
  -> Choose Correction or Reversal
  -> Review original and proposed impact
  -> Enter required reason/approved fields
  -> Confirm
  -> Updated record and trace
  -> Audit Entry
```

No direct delete control is presented. The original record remains recoverable from history.

### Administrator reminder flow

```text
Outstanding Bill or Administrator Dashboard
  -> Manual Reminder
  -> Review recipient and outstanding amount
  -> Choose approved channel/template when available
  -> Confirm
  -> Reminder Confirmation
```

No automatic or scheduled reminder route is included.

### Audit flow

```text
Administrator Dashboard or Financial Record
  -> Financial Audit History
  -> Filter / open entry
  -> Audit Entry Detail
  -> Open related due/payment/credit
```

The complete financial audit history is administrator-only within the
administered society. Residents and Committee members must not receive a
navigation link or direct route to the complete history.

## Loading, empty and error states

| State | Expected behavior |
| --- | --- |
| Initial loading | Preserve navigation shell and show local skeletons for financial totals or lists. |
| Refresh loading | Keep previously valid content visible and show a restrained progress indicator. |
| Empty society context | Explain that no approved society is available and provide safe support/contact action. |
| Empty dues | Resident: explain that no dues are available for associated flats. Committee/admin: explain that no dues exist and provide create action only where authorized. |
| Empty payments | Explain that no payments are recorded and offer record action for committee/admin. |
| Empty mismatch queue | Show that no mismatches need administrator review. |
| Empty credit state | Explain that no carry-forward credit is available; do not show zero as a negative balance unless approved. |
| Empty audit history | For an authorised administrator, explain that no audit entries exist. Residents and Committee members receive no audit-history route. |
| Unsaved form changes | Confirm before navigation away when a draft or financial form contains unsaved data. |
| Validation error | Identify the field, do not reset unrelated fields, and preserve the entered actual amount. |
| Mismatch | Save remains enabled when the actual amount differs; show a clear pending-review status and no false success that reconciliation is complete. |
| Offline | Prevent stale financial submission and explain that the action will need network access. |
| Network error | Provide retry, preserve form data, and never imply that a payment was processed. |
| Permission error | Return to an authorised route and do not disclose other society or record information. |
| Session expired | Return to sign-in; resume a safe non-financial context after reauthentication. |
| Conflict | Explain that the record changed elsewhere and ask the administrator to refresh before correction or reconciliation. |
| Success | State the actual saved or reviewed action and link to the resulting record. |

## Global interaction rules

- Use descriptive titles, such as `Record offline payment`, not generic `Submit` labels.
- Use Indian currency formatting for rupee amounts.
- Never imply that `Cash`, `UPI`, `Bank Transfer`, or `Cheque` is an online transaction.
- Use warning language for mismatch and reversal actions; do not use error language to block a permitted mismatch record.
- Avoid destructive red styling for ordinary field edits. Reserve stronger confirmation for reversal and similar financial consequences.
- Every financial success state should indicate whether an audit entry was created or a mismatch remains pending, as approved.

# Screen Inventory

## Scope and conventions

This inventory covers the confirmed MVP for Resident, Society Committee, and Society Administrator roles. It does not include visitor management, complaints, marketplace features, online payment processing, automatic reminders, or other out-of-scope features.

- A role or society switcher is shown only when the signed-in user has multiple authorised options.
- Society and flat data is always scoped to the user's approved memberships.
- Financial records are read-only where the role has no authority to change them.
- A mismatch is distinct from a successful payment reconciliation and must remain visible in any applicable workflow.
- Corrections, reversals, and edits preserve traceability and audit history.

## Shared screens

| Screen | Purpose | Primary actions | Entry points | Empty/loading/error states |
| --- | --- | --- | --- | --- |
| Welcome / Sign In | Authenticate the user. | Enter credentials or complete the approved sign-in action. | App launch; signed-out session. | Loading authentication; invalid credentials; network failure; account unavailable. |
| Account Access Pending | Explain when an account exists but society or role access is not yet confirmed. | Retry; contact society administrator. | Invited or newly created account without approved access. | Pending, rejected/disabled, and association unavailable states. |
| Society Context | Show the current society and, only when applicable, switch among authorised societies. | Select society. | Sign-in; profile or society control. | Only rendered for multiple memberships. Show no society option for a single society. |
| Role Context | Show the current role and, only when applicable, switch among authorised roles. | Select role. | Sign-in; profile or role control. | Only rendered for multiple authorised roles. No role switcher for one role. |
| Profile / Account | Show account details and the current approved society/role context. | Open account settings; sign out. | Tab or toolbar. | Account unavailable; sign-out failure. |
| No Access / Restricted | Explain that a requested screen or action is outside the user's authority. | Return; open an authorised screen. | Direct navigation or stale session. | Cross-society and insufficient-role errors. |
| Network / Retry | Recover from a failed load or action. | Retry; use cached content if available. | API or connection failure. | Loading, retrying, offline, and server error states. |

## Resident screens

| Screen | Purpose | Primary actions | Entry points |
| --- | --- | --- | --- |
| Resident Dashboard | Give a concise overview of the resident's society and associated flats. | Open maintenance bills; open payment history; select authorised flat context. | Resident tab; sign-in. |
| Maintenance Bills | List dues for the resident's associated flat(s). | Filter visible bills if approved; open bill details. | Dashboard; Maintenance tab. |
| Maintenance Detail | Show six-month bill total, expected monthly instalment, schedule, payments, outstanding balance, and credit context. | View instalment; view payment history; view credit. No in-app payment action. | Maintenance Bills. |
| Instalment Detail | Explain one scheduled monthly instalment and its payment status. | View associated payment; open bill detail. | Maintenance Detail. |
| Payment History | Show all payment records associated with the resident's flat(s). | Open a payment; filter if approved. | Dashboard; Maintenance Detail. |
| Payment Detail | Show actual amount, payment method, date, and review/mismatch status when applicable. | Read only. | Payment History. |
| Credit Detail | Explain an available or carried-forward credit and its next-cycle impact. | View associated bill. | Dashboard; Maintenance Detail. |
| Resident Society / Flat Context | Show approved society and flat association details. | Switch society or flat only if multiple approved memberships exist. | Profile; dashboard. |

### Resident dashboard states

- **Loading:** Show content placeholders, not fabricated totals.
- **Empty:** Explain that no maintenance bills or payments exist for the associated flat(s).
- **Partial:** Hide unavailable flat or society details without expanding scope.
- **Error:** Preserve context and offer retry.

## Society Committee screens

| Screen | Purpose | Primary actions | Entry points |
| --- | --- | --- | --- |
| Committee Dashboard | Show total dues, collected amount, pending amount, and flat-wise status for the committee's society. | Open dues; open flat status; record payment; open collection list. | Committee tab; sign-in. |
| Maintenance Due List | List draft, issued, and other approved due states within the society. | Create due; open due; filter if approved. | Dashboard; Maintenance tab. |
| Create Maintenance Due | Capture confirmed six-month due fields and applicable flats before issue. | Save draft; continue review; issue if approved workflow. | Maintenance Due List. |
| Draft Due Detail | Review and edit an unissued due. | Save changes; issue; cancel. Committee cannot edit after issue. | Maintenance Due List. |
| Issued Due Detail | View an issued due in read-only committee mode. | Record payment; view payments; view flat status. No edit or correction action. | Maintenance Due List. |
| Flat / Due Applicability | Select or review flats covered by a due. | Confirm applicability. | Create Maintenance Due. |
| Record Payment | Record an actual offline payment without processing money. | Enter flat, bill, actual amount, date, method and approved fields; save. | Dashboard; due detail; payment list. |
| Payment Success | Confirm that the payment record was saved. | Open payment; record another; return to context. | Record Payment. |
| Payment Method Detail | Capture method-specific information where approved for Cash, Bank Transfer, UPI or Cheque. | Enter reference or cheque information; return to record payment. | Record Payment. |
| Payment History / Society Payments | List payment records for society management. | Open payment; record payment. No correction or reversal control. | Dashboard; navigation. |
| Payment Detail (Committee) | Show payment record and mismatch status. | View; return. No edit, correct or reverse action. | Payment list. |
| Flat Collection Status | Show each flat's dues, collected amount, pending amount and status. | Open flat due/payment context. | Committee Dashboard. |
| Flat Maintenance Context | View the committee-authorised financial context for one flat. | Record payment; open due. | Flat Collection Status. |

### Committee restrictions

- Committee members cannot edit issued dues.
- Committee members cannot correct or reverse payments.
- Committee mismatch handling is limited to saving the actual receipt and showing that it is awaiting administrator review.
- Committee visibility of resident personal information is restricted to what is operationally needed for approved dues management, payment recording and collection monitoring.

## Society Administrator screens

| Screen | Purpose | Primary actions | Entry points |
| --- | --- | --- | --- |
| Administrator Dashboard | Provide society-level financial overview and operational queues. | Open maintenance; open payments; open mismatch queue; open credits; open audit history; open reminders. | Administrator tab; sign-in. |
| Maintenance Due Management | Create, view and edit dues within the administered society. | Create due; open draft or issued due. | Dashboard; navigation. |
| Maintenance Due Editor | Create or edit an unissued or issued due according to authority. | Save changes; issue; review impact. | Maintenance Due Management. |
| Payment and Collection List | View society-wide payment records and financial status. | Open record; record payment. | Dashboard; navigation. |
| Record Payment | Record an offline payment with full administrator authority. | Enter the approved fields; save; flag mismatch if required. | Dashboard; due detail; payment list. |
| Payment Detail (Administrator) | Review and manage the complete payment record. | Record approved edit, initiate correction or reversal, review mismatch. | Payment list. |
| Mismatch Review Queue | List mismatched offline payment records requiring reconciliation. | Open record; approve/reconcile or use an approved outcome; return. | Administrator Dashboard. |
| Mismatch Review Detail | Compare expected amount, actual amount and the allocation decision. | Approve/reconcile or apply an approved outcome. | Mismatch Queue. |
| Credit Management | Review and manage overpayment credits. | Open credit; apply or adjust according to approved rules. | Dashboard; due/payment context. |
| Credit Detail | Show credit source, amount, application and financial trace. | Review; open source payment or later cycle. | Credit Management. |
| Manual Reminder | Select a resident or outstanding due and initiate an approved reminder. | Review recipient/outstanding amount; send through approved channel; view confirmation. | Dashboard; due or resident context. |
| Reminder Confirmation | Confirm action initiation and any available delivery status. | Return; open resident context. | Manual Reminder. |
| Financial Audit History | Review audit entries for dues, payments, mismatch reviews, corrections, reversals and credit changes. | Filter approved fields; open audit entry. | Dashboard; financial detail. |
| Audit Entry Detail | Show actor, timestamp, action and before/after values. | Open related financial record. | Financial Audit History. |
| Society Configuration | Manage approved society settings. | Edit only approved fields. | Profile or administration navigation. |
| User and Association Management | Manage approved users, roles and flat associations. | Perform only approved lifecycle actions. | Profile or administration navigation. |

### Administrator restrictions

- Administration is limited to societies the user is authorised to administer.
- Ordinary edit, correction and reversal remain distinct actions.
- Hard deletion is not provided.
- The complete financial audit history is available to Society Administrators only within their administered society.

## Cross-role screens

| Screen | Purpose | Availability |
| --- | --- | --- |
| Society and Role Switcher | Change to another authorised society or role context. | Two separate controls; society switching is available only with multiple societies, role switching only with multiple authorised roles. |
| Financial Record Detail | Show a society-scoped record according to role authority. | Resident read-only; committee restricted; administrator full approved actions. |
| Confirmation / Destructive-Action Review | Confirm correction, reversal or another irreversible financial action. | Administrator only. |

## Required global states

- **Loading:** Skeleton or local progress indicator with preserved context.
- **Empty:** Explain why no records exist and provide a valid next action when available.
- **Offline:** Disallow stale actions and explain when data is not refreshed.
- **Network error:** Provide retry without resetting unsaved form input.
- **Permission error:** Never reveal cross-society data.
- **Session expired:** Return to sign-in and preserve safe return context where possible.
- **Server validation:** Attach errors to the relevant field or action.
- **Success:** Confirm the result and link to the resulting record or list.

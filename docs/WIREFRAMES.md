# Low-Fidelity Wireframes

## Wireframe conventions

- `[Action]` represents a tappable control.
- `{{Amount}}` represents a value calculated by the approved financial rules.
- A wireframe does not confirm unresolved fields, calculations or statuses.
- Society switching appears only for users with multiple authorised societies.
- Role switching appears only for users with multiple authorised roles.
- The MVP is not an online payment interface.

## 1. Resident Dashboard

```text
┌──────────────────────────────────────────┐
│ [Society name]              [Profile]    │
│ Flat: A-101                              │
├──────────────────────────────────────────┤
│ OUTSTANDING                              │
│ ₹ {{Out-standing Balance}}                │
│ [View Maintenance]                       │
├──────────────────────────────────────────┤
│ NEXT EXPECTED INSTALMENT                 │
│ ₹ {{Monthly Instalment}}                  │
│ Due: {{Date}}                             │
├──────────────────────────────────────────┤
│ CREDIT                                   │
│ ₹ {{Available Credit}}                    │
│ [View Credit]                            │
├──────────────────────────────────────────┤
│ RECENT PAYMENT                           │
│ ₹ {{Actual Amount}} · {{Method}}         │
│ {{Date}} · {{Status}}                    │
│ [View Payment History]                   │
├──────────────────────────────────────────┤
│ Maintenance  Payments  Profile          │
└──────────────────────────────────────────┘
```

- Show Society and flat names for the resident's approved context.
- Do not show a society or role switch control unless membership or role data requires it.
- Do not show an online Pay Now control.
- Mismatch status is shown as review state, not as an unapproved balance conclusion.

## 2. Committee Dashboard

```text
┌──────────────────────────────────────────┐
│ Society: {{Society Name}}                │
│ [Society Switcher if applicable]         │
├──────────────────────────────────────────┤
│ COLLECTION OVERVIEW                      │
│ Total dues       ₹ {{Total}}             │
│ Collected        ₹ {{Collected}}         │
│ Pending          ₹ {{Pending}}           │
│ [Open Collection Details]                │
├──────────────────────────────────────────┤
│ QUICK ACTIONS                            │
│ [Create Maintenance Due]                 │
│ [Record Offline Payment]                 │
├──────────────────────────────────────────┤
│ FLAT-WISE STATUS                         │
│ A-101   {{Status}}   ₹ {{Balance}}       │
│ A-102   {{Status}}   ₹ {{Balance}}       │
│ A-103   {{Status}}   ₹ {{Balance}}       │
│ [View All Flats]                         │
├──────────────────────────────────────────┤
│ Dashboard  Maintenance  Payments  Profile│
└──────────────────────────────────────────┘
```

- The four metrics use the calculation rules approved before release.
- Committee dashboard and flat detail are society-scoped.
- No edit-issued-due or correction/reversal actions appear.

## 3. Administrator Dashboard

```text
┌──────────────────────────────────────────┐
│ Society: {{Society Name}}                │
│ [Society Switcher if applicable]         │
├──────────────────────────────────────────┤
│ FINANCIAL OVERVIEW                       │
│ Total dues       ₹ {{Total}}             │
│ Collected        ₹ {{Collected}}         │
│ Pending          ₹ {{Pending}}           │
├──────────────────────────────────────────┤
│ REVIEW QUEUE                             │
│ Amount mismatches   {{Count}}  [Open]    │
│ Outstanding reminders {{Count}} [Open] │
├──────────────────────────────────────────┤
│ QUICK ACTIONS                            │
│ [Create / Edit Due]                      │
│ [Record Offline Payment]                 │
│ [Send Manual Reminder]                   │
├──────────────────────────────────────────┤
│ RECENT FINANCIAL ACTIVITY                │
│ {{Action}} · {{Amount}} · {{Time}}       │
│ [View Audit History]                     │
├──────────────────────────────────────────┤
│ Dashboard  Maintenance  Payments  More   │
└──────────────────────────────────────────┘
```

- Keep mismatch review separate from ordinary payment entry.
- Manual reminders remain an action, not an automated schedule.
- Complete financial audit history is available only to Society Administrators.

## 4. Maintenance Detail Screen

This layout applies to resident read-only and society financial contexts with role-based actions.

```text
┌──────────────────────────────────────────┐
│ < Maintenance Detail                     │
│ [Issued/Draft status]                    │
├──────────────────────────────────────────┤
│ SIX-MONTH BILL                           │
│ Cycle: {{Start}} – {{End}}               │
│ Bill total: ₹ {{Bill Total}}             │
│ Paid: ₹ {{Paid}}                         │
│ Outstanding: ₹ {{Outstanding}}           │
├──────────────────────────────────────────┤
│ EXPECTED MONTHLY INSTALMENT              │
│ ₹ {{Expected Monthly Amount}}            │
│ {{Schedule status / due dates}}          │
├──────────────────────────────────────────┤
│ INSTALMENT SCHEDULE                      │
│ Month 1   ₹ {{Amount}}   {{Status}}      │
│ Month 2   ₹ {{Amount}}   {{Status}}      │
│ ...                                      │
│ [View Full Schedule]                     │
├──────────────────────────────────────────┤
│ PAYMENTS                                 │
│ {{Date}} · ₹ {{Actual Amount}}           │
│ {{Method}} · {{Review Status}}           │
│ [View Payment History]                   │
├──────────────────────────────────────────┤
│ CREDIT                                   │
│ ₹ {{Credit}} · {{Credit Status}}         │
│ [View Credit]                            │
├──────────────────────────────────────────┤
│ Committee: [Record Offline Payment]      │
│ Admin: [Edit Due] [Record Payment]       │
└──────────────────────────────────────────┘
```

Role rules:

- **Resident:** No edit or record-payment action.
- **Committee:** Record payment only for an issued due. No edit-issued-due action.
- **Administrator:** Edit dues and record payments according to approved fields and audit rules.

## 5. Record Payment Screen

```text
┌──────────────────────────────────────────┐
│ < Record Offline Payment                 │
├──────────────────────────────────────────┤
│ Society  {{Society}}                     │
│ Flat     [Select flat]                   │
│ Bill     [Select maintenance bill]       │
├──────────────────────────────────────────┤
│ EXPECTED AMOUNT                          │
│ Monthly instalment  ₹ {{Monthly}}         │
│ Outstanding balance ₹ {{Outstanding}}     │
├──────────────────────────────────────────┤
│ ACTUAL AMOUNT RECEIVED                   │
│ ₹ [____________]                         │
├──────────────────────────────────────────┤
│ PAYMENT METHOD                           │
│ ( ) Cash                                 │
│ ( ) Bank Transfer                        │
│ ( ) UPI                                  │
│ ( ) Cheque                               │
├──────────────────────────────────────────┤
│ Payment date     [Select date]           │
│ Reference / notes [optional fields]      │
│ Evidence attachment [if approved]        │
├──────────────────────────────────────────┤
│ This records an offline receipt.         │
│ It does not process an online payment.   │
├──────────────────────────────────────────┤
│ [Cancel]                 [Save Record]   │
└──────────────────────────────────────────┘
```

Mismatch presentation:

```text
After actual amount entry:

┌──────────────────────────────────────────┐
│ AMOUNT REVIEW                            │
│ Actual received differs from the         │
│ expected amount.                         │
│                                          │
│ This record can still be saved and will  │
│ be flagged for administrator review.     │
│                                          │
│ [Save Record]                            │
└──────────────────────────────────────────┘
```

- The mismatch warning must not disable Save.
- Method-specific fields appear only for approved methods and remain field-validated.
- Cheque status and clearance behavior follow OPEN_DECISIONS.md.
- Save creates a payment record and audit entry; mismatch review remains separate.

## 6. Payment Success / Confirmation

```text
┌──────────────────────────────────────────┐
│ Payment Record Saved                     │
│                                          │
│ Flat: {{Flat}}                           │
│ Actual amount: ₹ {{Amount}}              │
│ Method: {{Method}}                       │
│ Status: {{Saved / Needs Review}}          │
│                                          │
│ [Open Payment]  [Record Another]         │
│ [Return to Context]                      │
└──────────────────────────────────────────┘
```

Do not confirm reconciliation, approval or credit application unless the approved workflow has completed it.

## 7. Mismatch Review Detail

```text
┌──────────────────────────────────────────┐
│ < Mismatch Review                        │
├──────────────────────────────────────────┤
│ PAYMENT                                  │
│ Flat: {{Flat}}                           │
│ Bill: {{Bill}}                           │
│ Method: {{Method}}  Date: {{Date}}       │
├──────────────────────────────────────────┤
│ EXPECTED    ₹ {{Expected}}               │
│ ACTUAL      ₹ {{Actual}}                 │
│ DIFFERENCE  ₹ {{Difference}}             │
├──────────────────────────────────────────┤
│ ALLOCATION [Approved options later]      │
├──────────────────────────────────────────┤
│ [Approve / Reconcile]                    │
│ [Use an approved outcome]                │
│ [Cancel]                                 │
└──────────────────────────────────────────┘
```

The approval outcome names must not be invented until resolved in the open decisions.

## 8. Payment Correction or Reversal

```text
┌──────────────────────────────────────────┐
│ < Confirm {{Correction / Reversal}}      │
├──────────────────────────────────────────┤
│ Original record will remain in history.  │
│                                          │
│ ORIGINAL  ₹ {{Original Amount}}          │
│ NEW       ₹ {{Proposed Amount}}          │
│ REASON    [Enter approved reason]        │
│                                          │
│ The resulting balance and credit impact  │
│ are previewed before confirmation.       │
├──────────────────────────────────────────┤
│ [Cancel]       [Confirm Action]          │
└──────────────────────────────────────────┘
```

- Available only to a Society Administrator.
- Hard deletion is not shown.
- Correction and reversal use separate controls and confirmations.

## 9. Manual Reminder

```text
┌──────────────────────────────────────────┐
│ < Send Payment Reminder                  │
├──────────────────────────────────────────┤
│ Recipient: {{Resident / Flat}}           │
│ Outstanding: ₹ {{Outstanding}}           │
│ Instalment: ₹ {{Expected}}               │
│ Delivery channel: {{Approved channel}}   │
├──────────────────────────────────────────┤
│ Message preview                          │
│ {{Approved template}}                    │
├──────────────────────────────────────────┤
│ [Cancel]          [Send Reminder]        │
└──────────────────────────────────────────┘
```

The screen must not imply that a reminder was delivered unless an approved delivery status exists.

## 10. Financial Audit History

```text
┌──────────────────────────────────────────┐
│ < Financial Audit History                │
│ [Filter: Approved fields] [Search]       │
├──────────────────────────────────────────┤
│ {{Date / Time}} · {{Actor}}              │
│ {{Action}}                               │
│ {{Before}} -> {{After}}                  │
│ [View Entry]                             │
├──────────────────────────────────────────┤
│ {{Date / Time}} · {{Actor}}              │
│ {{Action}}                               │
│ {{Before}} -> {{After}}                  │
│ [View Entry]                             │
└──────────────────────────────────────────┘
```

The audit list is authoritative but read-only. It is available only to Society Administrators for their administered society. Residents and Committee members do not have complete financial audit-history access.

# Expense Claims and Budget: Business Analysis Summary

A one-page summary based on the [original project](../../PowerPlatform/My%20Budgee%20Expense%20Tracker). The improvements and tests are suggestions. They have not been built or run.

## Problem

Staff and approvers cannot easily see what has been claimed, what is waiting or how much budget is left.

**People involved:** Requester, approver

## Process shown in the project

```mermaid
flowchart LR
    A[Expense logged: Pending] --> B[Approver told by email]
    B --> C{Approved?}
    C -- Yes --> D[Counts toward budget]
    C -- No --> E[Requester fixes and resubmits]
    E --> B
```

## Main rules

- Category and amount are required.
- Every expense starts as Pending.
- Only the approver can set the budget.

## Gaps and suggested improvements

| Gap | Suggested improvement |
|---|---|
| Approved expenses may still be editable. Locking them is listed as a future improvement. | Lock approved expenses, or send changes back for approval. |
| A missing receipt was found by the approver, not the app. | Require a receipt above an agreed amount. |
| Nothing warns when spending goes over budget. | Add a warning to both roles. |

## Tests to run first

1. Reject for a missing receipt, resubmit and approve. Check the history.
2. Edit an approved expense and check that it is blocked or reapproved.
3. Submit an amount that passes the budget.
4. Lower the budget below what is already spent.

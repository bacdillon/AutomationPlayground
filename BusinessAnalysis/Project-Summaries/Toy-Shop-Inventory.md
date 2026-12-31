# Toy Shop Inventory and Restocking: Business Analysis Summary

A one-page summary based on the [original project](../../PowerPlatform/Kiddy%20Lah%21%20Toy%20Shop%20Inventory%20Management%20System). The improvements and tests are suggestions. They have not been built or run.

## Problem

Low stock can go unnoticed, and restock decisions are hard to trace.

**People involved:** Shop staff, manager

## Process shown in the project

```mermaid
flowchart LR
    A[Dashboard shows low stock] --> B[Staff raise restock request]
    B --> C{Manager approves?}
    C -- Yes --> D[Stock update and closure]
    C -- No --> E[Not described]
```

## Main rules

- Requests follow four stages: Request, Approval, Stock Update, Closure.
- The manager approves each request.

## Gaps and suggested improvements

| Gap | Suggested improvement |
|---|---|
| Automatic stock updates are listed as a future improvement, so an approved request does not change the quantity by itself. | Update stock when goods arrive, not when the request is approved. |
| No rejection path is described. | Record the reason and tell the requester. |
| The low-stock level is not stated. | Agree a level for each item or category. |

## Tests to run first

1. Approve a request and check the item history and quantity.
2. Reject a request and check that it cannot be closed as approved.
3. Check status just above, on and below the low-stock level.
4. Request a quantity of zero or less.

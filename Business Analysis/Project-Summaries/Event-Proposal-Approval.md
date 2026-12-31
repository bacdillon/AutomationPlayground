# Event Proposal Approval: Business Analysis Summary

A one-page summary based on the [original project](../../PowerPlatform/Event%20Proposal%20Approval%20%26%20Notification). The improvements and tests are suggestions. They have not been built or run.

## Problem

Event proposals and decisions are easy to lose when handled in separate messages.

**People involved:** Submitter, approver, events team

## Process shown in the project

```mermaid
flowchart LR
    A[Proposal added to list: Pending] --> B[Approval sent to Teams and Outlook]
    B --> C{Approved?}
    C -- Yes --> D[Team told in Teams channel]
    C -- No --> E[Not shown in demo]
```

## Main rules

- Every proposal starts as Pending.
- A named approver decides.

## Gaps and suggested improvements

| Gap | Suggested improvement |
|---|---|
| The rejection path is not shown. | Tell the submitter why, and let them resubmit. |
| The list shows two similar proposals, one Pending and one Approved. | Find the cause and add a duplicate check. |
| No checks on date, participants or budget were shown. | Reject past dates and negative values. |

## Tests to run first

1. Approve a proposal and check that the list and Teams post match.
2. Reject a proposal and check that the submitter is told why.
3. Enter a past date and a negative budget.
4. Save the same proposal twice.

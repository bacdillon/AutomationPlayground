# IT Ticket Intake: Business Analysis Summary

A one-page summary based on the [original project](../../PowerPlatform/Automated%20Ticket%20Management%20System). The improvements and tests are suggestions. They have not been built or run.

## Problem

Support emails sit in an inbox, so issues can be missed and there is no shared list of open work.

**People involved:** Business user, support team, support lead

## Process shown in the project

```mermaid
flowchart LR
    A[User emails support] --> B[Planner task created]
    B --> C[Details posted in Teams]
    C --> D[Support team works the ticket]
```

## Main rules

- Each support email creates one task.
- The subject becomes the title, and the sender is recorded.

## Gaps and suggested improvements

| Gap | Suggested improvement |
|---|---|
| A high-importance email creates a Medium-priority task. | Set task priority from the email importance. |
| Long descriptions are cut short and include a security banner. | Remove the banner and keep the full text. |
| Users get no confirmation, and repeat emails create repeat tickets. | Send a reference number and flag likely duplicates. |

## Tests to run first

1. Send a high-importance email and compare the task priority.
2. Send a long description and check that none is lost.
3. Send the same issue twice.
4. Send an email with no subject.

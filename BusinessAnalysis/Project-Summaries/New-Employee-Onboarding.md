# New Employee Onboarding: Business Analysis Summary

A one-page summary based on the [original project](../../PowerPlatform/New%20Employee%20Onboarding%20Automation). The improvements and tests are suggestions. They have not been built or run.

## Problem

HR collects new starter details by email and retypes them, so steps get missed and nobody can see progress.

**People involved:** New employee or HR (submits), approver, HR coordinator

## Process shown in the project

```mermaid
flowchart LR
    A[Form submitted] --> B[Record created: Pending approval]
    B --> C{Approved?}
    C -- Yes --> D[Create folder, send welcome email]
    D --> E[Check equipment need]
    C -- No --> F[Save reason, send rejection email]
```

## Main rules

- Every core form question is required.
- No onboarding step runs before approval.
- The decision and comments are saved with the record.

## Gaps and suggested improvements

| Gap | Suggested improvement |
|---|---|
| The form collects personal details, but access is listed only as a future improvement. | Limit the list and folders to HR before real use. |
| Equipment needs are checked, but no request to IT is described. | Create an IT request with an owner and due date. |
| Nothing covers an approver who does not respond. | Add a reminder before the start date. |

## Tests to run first

1. Approve a request and check the status, folder and welcome email.
2. Reject a request and check that no folder or welcome email is created.
3. Submit an invalid email address and check that the form stops it.
4. Open the record as someone outside HR and check that access is denied.

# IT Helpdesk Agent: Business Analysis Summary

A one-page summary based on the [original project](../../Microsoft%20Copilot%20Studio/Intelligent%20IT%20Helpdesk%20Support). The improvements and tests are suggestions. They have not been built or run.

## Problem

Employees contact the service desk just to ask where their ticket stands.

**People involved:** Employee, service desk, agent owner

## Process shown in the project

```mermaid
flowchart LR
    A[User gives email] --> B[User gives incident number]
    B --> C[Agent finds ticket in ServiceNow]
    C --> D[Agent replies in user language]
```

## Main rules

- The user gives a registered email first.
- Incident numbers are INC and seven digits.
- Answers come from the ServiceNow record.

## Gaps and suggested improvements

| Gap | Suggested improvement |
|---|---|
| An email address is the only identity check shown. Someone could enter a colleague's address and see their details. | Use the signed-in Microsoft account instead. |
| Unknown emails and incident numbers are not shown. | Give a clear reply that reveals nothing about other people. |
| Policy answers are described but not demonstrated. | Test them against approved articles. |

## Tests to run first

1. Enter a colleague's email and check that access is refused.
2. Ask for a ticket that belongs to someone else.
3. Enter an incident number in the wrong format, then one that does not exist.
4. Ask a policy question with no matching article. The agent should say it does not know.

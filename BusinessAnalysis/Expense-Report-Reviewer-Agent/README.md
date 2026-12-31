# Expense Report Reviewer Agent: Requirements and Test Pack

An AI agent in Microsoft Teams that checks an expense report before it goes to a manager.

> **Portfolio exercise.** This pack is based on a demo project and uses made-up data. No real client has approved it, and the tests have not been run yet.

## Overview

Employees upload an Excel expense report in Teams. The agent looks for duplicates and wrong accounting codes, then lists what to fix. In the demo it reviewed 12 items worth $5,058.89 and flagged one possible duplicate and one wrong code.

The agent advises and people decide. This pack turns the demo into testable requirements and closes the gaps found in review.

## What is in this pack

| Folder | Contents |
|---|---|
| [1-process-maps](1-process-maps) | Current and proposed process in BPMN 2.0, with PNG and SVG copies |
| [2-requirements](2-requirements) | Requirements in [PDF](2-requirements/Expense-Report-Reviewer-Agent-Requirements.pdf) and [Word](2-requirements/Expense-Report-Reviewer-Agent-Requirements.docx): 4 business rules, 5 user stories and 15 requirements |
| [3-testing](3-testing) | [Test workbook](3-testing/Expense-Report-Reviewer-Agent-Test-Pack.xlsx) with 19 test cases, traceability, defect log and UAT sign-off, plus test data |

## Proposed process

![The agent also checks the file and total. Every issue is corrected or explained, and changed reports are checked again.](1-process-maps/expense-proposed.png)

The agent also checks the file and total. Every issue is corrected or explained, and changed reports are checked again. See also the [current solution](1-process-maps/expense-current.png).

## What the review found

I reviewed the project README and found eight gaps. The main ones:

1. **"Duplicate" is not defined.** The demo flagged two flights a day apart that could be an outbound and a return trip.
2. **Nobody knows where the accounting code rules are kept,** so the agent's advice cannot be checked against policy.
3. **AI answers can vary.** Nothing shows that the same report gets the same result twice, so the pack includes a five-run test.

All of them are in the Review Findings sheet, with the assumption used until each is answered.

## Status

| Item | Status |
|---|---|
| Requirements | Draft 0.1, not approved |
| Test cases | Written, not run |
| Defects | None logged, as testing has not started |

## Related work

[Original project and demo](../../Microsoft%20Copilot%20Studio/Expense%20Report%20Reviewer%20Agent)

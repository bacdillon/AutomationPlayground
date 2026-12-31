# Agentic Invoice Approval: Requirements and Test Pack

A UiPath process where a robot reads invoices, an AI agent clears routine ones and a person decides the rest.

> **Portfolio exercise.** This pack is based on a demo project and uses made-up data. No real client has approved it, and the tests have not been run yet.

## Overview

The robot extracts vendor, invoice number, date and total. The AI agent then approves the invoice or sends it to a reviewer with a reason. In the demo a $10,825 invoice was sent for review as "Over limit" and rejected.

The main gap is that the README describes no fixed check behind the AI decision. If the agent wrongly clears an invoice, nothing is described that would stop it.

## What is in this pack

| Folder | Contents |
|---|---|
| [1-process-maps](1-process-maps) | Current and proposed process in BPMN 2.0, with PNG and SVG copies |
| [2-requirements](2-requirements) | Requirements in [PDF](2-requirements/Agentic-Invoice-Approval-Requirements.pdf) and [Word](2-requirements/Agentic-Invoice-Approval-Requirements.docx): 5 business rules, 5 user stories and 15 requirements |
| [3-testing](3-testing) | [Test workbook](3-testing/Agentic-Invoice-Approval-Test-Pack.xlsx) with 19 test cases, traceability, defect log and UAT sign-off, plus test data |

## Proposed process

![Fixed rules run before the AI agent. Anything unreadable, over the limit or uncertain goes to a person.](1-process-maps/invoice-proposed.png)

Fixed rules run before the AI agent. Anything unreadable, over the limit or uncertain goes to a person. See also the [current solution](1-process-maps/invoice-current.png).

## What the review found

I reviewed the project README and found eight gaps. The main ones:

1. **No fixed check is described behind the AI decision.** A wrong answer could approve a large invoice with no human review.
2. **The approval limit is not stated.** $10,825 was "Over limit", but no figure is given.
3. **Duplicate invoices are not mentioned,** so the same invoice might be approved twice.

All of them are in the Review Findings sheet, with the assumption used until each is answered.

## Status

| Item | Status |
|---|---|
| Requirements | Draft 0.1, not approved |
| Test cases | Written, not run |
| Defects | None logged, as testing has not started |

## Related work

[Original project and demo](../../UiPath/Agentic%20Orchestration%20Invoice%20Processing%20with%20Human-in-the-Loop)

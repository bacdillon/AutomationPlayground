# Procurement Strategy Approval: Requirements and Test Pack

A SharePoint and Power Automate workflow that takes a procurement strategy through manager, finance and board approval.

> **Portfolio exercise.** This pack is based on a demo project and uses made-up data. No real client has approved it, and the tests have not been run yet.

## Overview

Each strategy needs three decisions in a fixed order before it can go to tender. The workflow sends each request, moves the strategy on and tells the author the outcome.

The demo covered approval at every stage and rejection by the manager. Rejection by finance and the board was not run.

## What is in this pack

| Folder | Contents |
|---|---|
| [1-process-maps](1-process-maps) | Current and proposed process in BPMN 2.0, with PNG and SVG copies |
| [2-requirements](2-requirements) | Requirements in [PDF](2-requirements/Procurement-Strategy-Approval-Requirements.pdf) and [Word](2-requirements/Procurement-Strategy-Approval-Requirements.docx): 4 business rules, 5 user stories and 15 requirements |
| [3-testing](3-testing) | [Test workbook](3-testing/Procurement-Strategy-Approval-Test-Pack.xlsx) with 21 test cases, traceability, defect log and UAT sign-off, plus test data |

## Proposed process

![Adds a completeness check, a fixed document version, saved comments and reminders for reviewers.](1-process-maps/procurement-proposed.png)

Adds a completeness check, a fixed document version, saved comments and reminders for reviewers. See also the [current solution](1-process-maps/procurement-current.png).

## What the review found

I reviewed the project README and found eight gaps. The main ones:

1. **A resubmitted strategy could be skipped.** The rule that stops duplicate requests may also block a second manager review.
2. **The stage may be editable by hand,** which could let someone mark a strategy as Approved.
3. **The document could change after the manager approves it,** so finance might approve different content.

All of them are in the Review Findings sheet, with the assumption used until each is answered.

## Status

| Item | Status |
|---|---|
| Requirements | Draft 0.1, not approved |
| Test cases | Written, not run |
| Defects | None logged, as testing has not started |

## Related work

[Original project and demo](../../PowerPlatform/Procurement%20Strategy%20Approval%20v2)

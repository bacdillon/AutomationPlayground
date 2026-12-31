# CRM Login Test Pack

A test pack for the login page of a custom, SAP CX-styled CRM. It adds to the three automated tests in the original project.

> **Portfolio exercise.** This pack is based on a demo project and uses made-up data. No real client has approved it, and the tests have not been run yet.

## Overview

The original UiPath suite covers valid login, invalid login and logout. It also reports by email when something goes wrong.

This pack adds the cases those three do not cover, such as blank fields, wrong passwords, page access after logout and how results are reported.

## What is in this pack

| Folder | Contents |
|---|---|
| [1-process-maps](1-process-maps) | Process map in BPMN 2.0, with PNG and SVG copies |
| [2-testing](2-testing) | [Test workbook](2-testing/CRM-Login-Test-Pack.xlsx) with 15 test cases, traceability and a defect log, plus test data |

## Process map

![Each run records Pass, Fail or Blocked, then emails a report.](1-process-maps/crm-login-test-flow.png)

Each run records Pass, Fail or Blocked, then emails a report.

## What the review found

I reviewed the project README and found four gaps. The main ones:

1. **"Error Occurred: False" does not mean the test passed.** It only says the automation did not hit an error.
2. **Storage of test passwords is not described,** and the project is in GitHub.

All of them are in the Review Findings sheet, with the assumption used until each is answered.

## Status

| Item | Status |
|---|---|
| Test cases | Written, not run |
| Defects | None logged, as testing has not started |

## Related work

[Original project and demo](../../UiPath/Common%20Basic%20Test%20Automation%20CRM%20Login%20Validation%20with%20SAP%20CX)

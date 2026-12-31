# Loan Application Processing: Requirements and Test Pack

A business analysis pack for automating a bank's loan application process. It takes the process from its current state through requirements, business rules, test cases and traceability.

> **Portfolio exercise.** UiBank is a practice site and all data is made up. No real client has approved these documents, and the tests have not been run yet.

## The problem

Loan Officers copy 100 to 300 applications a week from an emailed CSV into a bank portal, then copy each result back. The process document puts this at 15 minutes per application, or 25 to 75 hours a week.

## What is in this pack

| Folder | Contents |
|---|---|
| [1-process-maps](1-process-maps) | Current and proposed process in BPMN 2.0, with PNG and SVG copies |
| [2-requirements](2-requirements) | Requirements document in [PDF](2-requirements/Loan-Application-Requirements.pdf) and [Word](2-requirements/Loan-Application-Requirements.docx): 5 business rules, 7 user stories, 16 functional and 4 non-functional requirements |
| [3-testing](3-testing) | [Test workbook](3-testing/Loan-Application-Test-Pack.xlsx) with 32 test cases, traceability, defect log and UAT sign-off, plus 6 test data files |

## Proposed process

![Proposed loan process: the robot checks, submits and records each application, and the Loan Officer resolves exceptions](1-process-maps/loan-to-be.png)

The robot checks the data, but UiBank alone makes the credit decision. A person handles every exception.

See also the [current process](1-process-maps/loan-as-is.png).

## What the review found

I compared the original process document, solution design and README, and found eight problems. These three matter most:

1. **The age rule reads backwards.** It says age "should be less than 18", which would accept only minors.
2. **The retry rule could create duplicate loans.** Rerunning after a crash could submit the same application twice. The new design retries only when nothing was submitted.
3. **The time target may not fit the day.** At 3 minutes each, 300 applications take 15 hours.

All eight are in section 9 of the requirements document, with the assumption used until each one is answered.

## Status

| Item | Status |
|---|---|
| Requirements | Draft 0.1, not approved |
| Test cases | Written, not run |
| Defects | None logged, as testing has not started |

## Open the process maps in Bizagi Modeler

1. Download the `.bpmn` file.
2. In Bizagi Modeler, choose the option to import from BPMN.
3. Check the layout, then save it as a Bizagi file.

## Related work

The original [process document, solution design and demo](../../UiPath/Loan%20Application%20Processing%20from%20Process%20Discovery%20to%20Automation) are in the UiPath folder.

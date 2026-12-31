# COE Co-Pilot: Requirements and Test Pack

A web app that helps Singapore car owners decide whether to renew their COE or sell the car and replace it.

> **Portfolio exercise.** This pack is based on a student capstone project for Motorist Pte Ltd and uses sample loan rates and insurance prices. Motorist has not approved it. Automated checks have been run on the prototype. Usability and compliance tests have not.

## Overview

The owner moves sliders for the car, cash and loan. The app compares renewing for 5 or 10 years with selling and replacing, shows how the renewal is funded, offers three loan packages and three insurance plans, and builds one quote to take away. In the demo, Wei Jie saves $13,167 by renewing for five years and Serene saves $55,203 by renewing for ten.

This pack turns the capstone report and the prototype into testable requirements and records what was checked.

## What is in this pack

| Folder | Contents |
|---|---|
| [1-process-maps](1-process-maps) | Current and proposed renewal journey in BPMN 2.0, with PNG and SVG copies |
| [2-requirements](2-requirements) | Requirements in [PDF](2-requirements/COE-Co-Pilot-Requirements.pdf) and [Word](2-requirements/COE-Co-Pilot-Requirements.docx): 7 business rules, 6 user stories, 12 functional and 6 non-functional requirements |
| [3-testing](3-testing) | [Test workbook](3-testing/COE-Co-Pilot-Test-Pack.xlsx) with 27 test cases, traceability, defect log and UAT sign-off, plus test data |
| [4-prototype](4-prototype) | The app ([index.html](4-prototype/index.html)) and the walkthrough README that follows the demo video |

## Proposed process

![The owner enters details once. COE Co-Pilot compares the options and builds one quote. The advisor step is proposed and is not built.](1-process-maps/coe-proposed.png)

The owner enters details once, and COE Co-Pilot compares the options and builds one quote. The advisor step is proposed and is not built. See also the [current journey](1-process-maps/coe-current.png).

## What the review found

I compared the capstone report, the README and the app, and found ten gaps. The main ones:

1. **There are two sets of figures.** The report's tests match the app's Demo numbers. The README uses Real COE rules. Every figure should say which set it uses.
2. **Demo numbers can mislead.** They charge the full PQP for a 5-year renewal, so Wei Jie appears better off selling. Real COE rules show renewing is $13,013 cheaper.
3. **Saved inputs were not restored after a reload.** The app saved them, but the first draw overwrote the saved values (DEF-01). This is fixed in the prototype in this pack and retested.

All of them are in the Review Findings sheet, with the assumption used until each is answered.

## Status

| Item | Status |
|---|---|
| Requirements | Draft 0.1, not approved |
| Test cases | 27 written. 21 passed, 4 blocked (feature not built), 2 not run |
| Defects | 1 found and closed: DEF-01, saved inputs were not restored (Low) |

## Run it

Open [4-prototype/index.html](4-prototype/index.html) in a browser and choose **Real COE rules**. Nothing needs installing.

## Related work

The full capstone report is not included in this repository.

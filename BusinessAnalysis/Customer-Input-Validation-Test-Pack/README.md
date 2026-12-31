# Customer Input Validation Test Pack

A test pack for a Power Automate Desktop robot that checks customer records before entering them in a web form.

> **Portfolio exercise.** This pack is based on a demo project and uses made-up data. No real client has approved it, and the tests have not been run yet.

## Overview

The robot checks name, zip code and email, submits valid records and writes a reason for the rest. In the demo 4 of 10 records were submitted and 6 were flagged.

This pack tests each rule at its limits and covers what the demo did not show, such as running the same file twice.

## What is in this pack

| Folder | Contents |
|---|---|
| [1-process-maps](1-process-maps) | Process map in BPMN 2.0, with PNG and SVG copies |
| [2-testing](2-testing) | [Test workbook](2-testing/Customer-Input-Validation-Test-Pack.xlsx) with 18 test cases, traceability and a defect log, plus test data |

## Process map

![Only records that pass every check are entered in the form.](1-process-maps/validation-flow.png)

Only records that pass every check are entered in the form.

## What the review found

I reviewed the project README and found five gaps. The main ones:

1. **The email rule accepts bad addresses.** "@." could pass.
2. **Running the same file twice could create duplicate customers.**
3. **The zip code rule fits only some countries.** It would reject every US zip code.

All of them are in the Review Findings sheet, with the assumption used until each is answered.

## Status

| Item | Status |
|---|---|
| Test cases | Written, not run |
| Defects | None logged, as testing has not started |

## Related work

[Original project and demo](../../PowerPlatform/Input%20Validation)

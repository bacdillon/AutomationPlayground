# Medical Equipment Alerts: Business Analysis Summary

A one-page summary based on the [original project](../../UiPath/Medical%20Equipment%20Maintenance%20%26%20Calibration%20Tracker). The improvements and tests are suggestions. They have not been built or run.

## Problem

Overdue maintenance or calibration is easy to miss when someone has to check a list.

**People involved:** Maintenance team, clinical staff, equipment manager

## Process shown in the project

```mermaid
flowchart LR
    A[Robot reads equipment file] --> B{Any date passed?}
    B -- Yes --> C[Email with equipment details]
    B -- No --> D[Write to log]
    C --> E[Team acts]
```

## Main rules

- An item is overdue once its maintenance or calibration date has passed.
- The alert names the item and which date is overdue.

## Gaps and suggested improvements

| Gap | Suggested improvement |
|---|---|
| The dashboard uses a database and the robot reads an Excel file. How they stay matched is not shown, so an overdue device could be missed. | Use one data source. |
| The demo starts the robot by hand. | Run it daily and alert someone if it fails. |
| Nobody has to confirm an alert. | Track acknowledgement and escalate if there is none. |

## Tests to run first

1. Check items due yesterday, today and tomorrow.
2. Use an item with both dates overdue and check for one clear email.
3. Leave a date blank or invalid and check that it is reported, not skipped.
4. Change a date in the dashboard and check that the robot uses it.

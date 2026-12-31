# Automation Task Intake: Business Analysis Summary

A one-page summary based on the [original project](../../PowerPlatform/Pedal%20Paradise%20Task%20Intake). The improvements and tests are suggestions. They have not been built or run.

## Problem

A business cannot choose what to automate without a consistent view of the work and the time it takes.

**People involved:** Staff, process improvement lead

## Process shown in the project

```mermaid
flowchart LR
    A[Staff describe a task] --> B{Follows clear steps?}
    B -- Yes --> C[Ask for the steps]
    B -- No --> D[Save to list]
    C --> D
    D --> E[Lead reviews tasks]
```

## Main rules

- Description, weekly hours and repetitiveness are required.
- Steps are required only if the task follows a clear process.

## Gaps and suggested improvements

| Gap | Suggested improvement |
|---|---|
| Nothing ranks the tasks, so hours alone could decide. | Score hours, repetitiveness and clear steps together. |
| A submission has no status or owner. | Add New, Under review, Chosen and Declined. |
| Hours are the submitter's own estimate. | Check the top tasks by observation before building. |

## Tests to run first

1. Tick and untick the clear steps box, then submit.
2. Enter zero, negative and more than 168 weekly hours.
3. Leave each required field blank.
4. Submit twice quickly and check for one record.

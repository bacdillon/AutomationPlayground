# Invoice Entry Robot (Alfred): Business Analysis Summary

A one-page summary based on the [original project](../../UiPath/Meet%20Alfred%20Invoice%20Processing%20%28REFramework%29). The improvements and tests are suggestions. They have not been built or run.

## Problem

Staff open emailed invoices and retype the details, which is slow and leads to mistakes.

**People involved:** Finance team, robot support

## Process shown in the project

```mermaid
flowchart LR
    A[Invoice email arrives] --> B[Robot reads each invoice]
    B --> C{Details complete?}
    C -- Yes --> D[Enter in order system]
    C -- No --> E[Email the reason]
    D --> F[Summary report]
    E --> F
```

## Main rules

- An invoice needs a number and customer billing details.
- Data problems are reported. System errors can be retried.
- If no email arrives, the team is told.

## Gaps and suggested improvements

| Gap | Suggested improvement |
|---|---|
| Checks for missing details are described, but not for wrong ones, such as a misread total. | Check that line items add up to the total, and send unclear readings to a person. |
| Duplicate invoices are not mentioned. | Check the vendor and invoice number before entry. |
| A retry after submission could enter an invoice twice. | Check the order system before retrying. |

## Tests to run first

1. Send a valid PDF and JPG and compare every field.
2. Send an invoice with no number.
3. Send the same invoice twice.
4. Stop the order system straight after submission, then restart it.

# Business Analysis and Testing

Requirements, process maps and test packs for projects in this portfolio.

> **Portfolio exercise.** All data is made up. No real client has approved these documents, and the tests have not been run yet.

## Full packs

Process maps, requirements, business rules, test cases and traceability.

| Pack | Requirements | Tests | A problem the review found |
|---|---|---|---|
| [Loan Application Processing](Loan-Application-Processing) | 20 | 32 | A retry rule could submit the same loan twice |
| [Expense Report Reviewer Agent](Expense-Report-Reviewer-Agent) | 15 | 19 | The meaning of a duplicate is not defined |
| [Procurement Strategy Approval](Procurement-Strategy-Approval) | 15 | 21 | A resubmitted strategy could be skipped |
| [Agentic Invoice Approval](Agentic-Invoice-Approval) | 15 | 19 | No fixed check is described behind the AI decision |

## Test packs

| Pack | Tests | A problem the review found |
|---|---|---|
| [CRM Login](CRM-Login-Test-Pack) | 15 | "No error" is reported as if it meant "passed" |
| [Customer Input Validation](Customer-Input-Validation-Test-Pack) | 18 | The email rule accepts bad addresses |

## One-page summaries

| Project | Main gap |
|---|---|
| [New Employee Onboarding](Project-Summaries/New-Employee-Onboarding.md) | Access to personal details is not restricted |
| [Event Proposal Approval](Project-Summaries/Event-Proposal-Approval.md) | The rejection path is not shown |
| [IT Ticket Intake](Project-Summaries/IT-Ticket-Intake.md) | Urgent emails become Medium-priority tasks |
| [Toy Shop Inventory and Restocking](Project-Summaries/Toy-Shop-Inventory.md) | Approval does not update the stock quantity |
| [Expense Claims and Budget](Project-Summaries/Expense-Claims-and-Budget.md) | Approved expenses may still be editable |
| [Medical Equipment Alerts](Project-Summaries/Medical-Equipment-Alerts.md) | The dashboard and robot use different data |
| [IT Helpdesk Agent](Project-Summaries/IT-Helpdesk-Agent.md) | Email address is the only identity check shown |
| [Invoice Entry Robot (Alfred)](Project-Summaries/Invoice-Entry-Robot.md) | Misread invoice details may not be caught |
| [Automation Task Intake](Project-Summaries/Automation-Task-Intake.md) | Nothing ranks the tasks |

# Expense Report Reviewer Agent

## Project Overview

The Expense Report Reviewer Agent is an AI agent in Microsoft Teams that checks an employee's expense report before it goes to a manager. The employee uploads an Excel expense report in a chat, and the agent reads it, looks for duplicate items, checks the accounting code on each expense, and returns a clear summary of what needs to be fixed.

The use case shown is a travel expenses report for an employee named Nellie, with 12 expense items and a total of $5,058.89.

**Main technologies shown:** Microsoft Teams (agent chat), an AI agent, Excel expense report upload and reading, structured response formatting. The video does not show how the agent was built, so the agent platform and model are not named here.

## Business Problem & Objectives

An expense report normally needs a person to check it for repeated claims and wrong accounting codes before approval. The video does not show the manual process, but the agent suggests the aim is to catch these errors before the report reaches the manager.

**Objectives**

- Let employees check their own expense report before submitting it.
- Detect duplicate expense items.
- Check that each expense has the right accounting code for the type of spend.
- Return a clear list of what to fix, so the manager receives a cleaner report.

## Solution

The employee chats with the agent in Teams, uploads the report, and receives the review in the same conversation.

**End-to-end workflow**

1. Open the chat with Expense Report Reviewer Agent in Teams. The agent greets the user and asks how it can help.
2. The employee asks the agent to take a look at their report.
3. The agent replies that the expense report must be uploaded to the chat window.
4. The employee attaches an Excel file, a travel expenses report. Teams notes that it is uploading a copy because a file with the same name is already shared in a Teams chat.
5. The report is sent in the chat.
6. The agent says it is reading the expense report and asks the user to wait.
7. The agent confirms it has read the report and will perform a few checks for errors.
8. The chat then waits while the agent works.
9. The first result is a duplicate check: Singapore Airlines appears twice, on 2025-11-14 and 2025-11-15, for $850.00 each.
10. The agent keeps reviewing every line item. No new message appears for a while.
11. The main response arrives: a full classification review of all 12 expense items.
12. The response includes the agent's own working notes, as it checks each item against the accounting codes.
13. Every item is listed with its vendor, date, amount, accounting code and a Correct or Incorrect status.
14. Eleven items are marked Correct. NTUC FairPrice, a supermarket, is coded 5007 Office Supplies and is marked Incorrect.
15. The agent says the code should change to 5001 Meals & Entertainment.
16. Finally, the agent gives a summary for the employee, Nellie, submitted 2025-11-23, with a total of $5,058.89.
17. The summary lists the duplicate item and the misclassified item, confirms the other 10 items are fine, and asks the employee to fix both before submitting the report to the manager.

## Solution Architecture & Technologies

| Component | Role |
|---|---|
| Microsoft Teams chat | Where the employee talks to the agent and uploads the report |
| Expense Report Reviewer Agent | Reads the report, runs the checks and writes the review |
| Excel expense report (Travel Expenses Report) | The input: vendor, date, amount and accounting code per item |
| Accounting codes (5001 Meals & Entertainment, 5002 Airfare, 5003 Ground Transportation, 5004 Hotel & Lodging, 5007 Office Supplies) | Codes the agent compares each expense against |
| Structured response | Review tables, action notes and a final summary |

```mermaid
flowchart LR
    A[Employee uploads Excel report in Teams] --> B[Agent reads the report]
    B --> C[Duplicate check]
    B --> D[Accounting code check]
    C --> E[Review summary in the chat]
    D --> E
```

The video does not show where the accounting code rules or the agent instructions are stored, so the diagram shows only what was demonstrated.

## Controls & Validation

- **Duplicate detection:** the same vendor, amount and code on two consecutive dates is flagged, with a note to confirm whether two flights were taken or it was an accidental duplicate.
- **Accounting code check:** each item is compared with the expected code for its type of spend and marked Correct or Incorrect.
- **Human in the loop:** the agent recommends changes only. The employee decides and updates the report before submitting it.
- **Clear status:** a short progress message tells the user when the agent is reading and when the checks begin.

No approval routing, audit log or error handling was shown.

## Business Value

- Catches a duplicate claim and a wrong accounting code before the manager sees the report.
- Gives employees a quick self-check in the tool they already use, Teams.
- Gives a consistent, readable summary: duplicates, misclassified items and items with no issues.

## Skills Demonstrated

- Process analysis of expense report review
- Designing a conversational AI agent with defined checks and a response format
- Prompting an AI agent with business rules (duplicates and accounting codes)
- Teams-based file upload and chat experience

## Future Enhancements

These are potential future enhancements, not existing functionality.

- Hide the agent's internal working notes. The video shows long drafting text, including the agent debating its own instructions, before the final response.
- Check the typed request. The first message appears in the chat as wrapped markup around "take a look my report".
- Confirm the duplicate rule. Two flights on consecutive days at the same amount may be genuine, so the agent asks the employee to verify.
- Explain the one-code correction with a source reference, and review the rule that classifies a grocery store under Meals & Entertainment.
- Check why a new "reading your expense report" message appears again after the summary.
- Add more checks, such as receipts, policy limits and totals.
- Send the cleaned report onward to the manager for approval.

## Final Summary

The Expense Report Reviewer Agent helps employees check an expense report before submitting it. They upload an Excel file in Teams, and the agent finds a duplicate Singapore Airlines claim and a grocery purchase coded as Office Supplies. It returns a clear summary with the fixes needed, so managers receive a cleaner report with less manual checking.

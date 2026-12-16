# Event Proposal Approval & Notification

## Project Overview

This project is an automated approval workflow for event and activity proposals at Pedal Paradise. A proposal is entered as an item in a SharePoint list named **Event Activities**. A Power Automate flow then starts an approval, sends the request to the approver in Teams and Outlook, and posts the proposal details to a Teams channel.

The use case is a team that needs a controlled way to submit event proposals, such as the Bike Safety Inspection Day shown in the demo, and get a recorded decision.

**Main technologies shown:** SharePoint Online list, Power Automate (cloud flow), Approvals (Teams and Outlook), Microsoft Teams channel messaging, Outlook email.

## Business Problem & Objectives

Event proposals normally need a person to review the details, check the budget and date, and give a decision. The video does not show the previous manual process, but the flow suggests the intent is to avoid chasing approvers by message or email and to keep proposals and decisions in one place.

**Objectives**

- Capture each proposal in a structured list, with name, date, venue, participants, speaker, budget, proposal file and submitter.
- Route each new proposal to an approver automatically.
- Let the approver respond from Teams or from Outlook.
- Notify the team in a Teams channel.
- Keep an approval status and a run history for each proposal.

## Solution

The solution starts when an item is created in the Event Activities list. The flow requests an approval, waits for the response, checks the outcome and posts a message to Teams.

**End-to-end workflow**

1. Open the Pedal Paradise SharePoint site, which holds the Event Activities list.
2. Review the Power Automate flow behind it: it starts when an item is created, and its last step posts a message to a Teams channel.
3. Add a new proposal, starting with the event name (Bike Safety Inspection Day).
4. Enter the event date (2026-11-14), the venue (Pedal Paradise Workshop) and the number of participants (60).
5. Select External Speaker as Yes and set the budget to 1,000.
6. Enter the proposal file name (Safety_Inspection_Day.pdf).
7. Choose the submitter from the people picker (BAC SAY RON). The approval status defaults to Pending.
8. Open the supporting guide, a Cycling Safety Inspection Day checklist.
9. Attach the guide and save the item.
10. The new item appears in the list with the status Pending.
11. In Power Automate, the flow starts an approval and waits for a response. It is tested manually using a recently used trigger.
12. The approval is assigned to the approver and shows the event name, budget, date and submitter. A condition then checks whether the outcome equals Approve.
13. While the flow is running, a request arrives in Teams Approvals with Approve and Reject buttons and the event details.
14. The same request arrives by email in Outlook, with Approve and Reject options and a box for comments.
15. The approver selects Approve.
16. Teams shows a workflow post with the proposal details, and Teams Approvals shows the final status Approved with the request and approval times.
17. Outlook shows an Approved email confirming the decision.
18. Back in SharePoint, the list shows the item as Approved.
19. The Teams channel post lists the event name, date, venue, participants, file and budget.
20. The flow overview lists the latest run as Succeeded. All four steps succeeded and the approval step took 36 seconds.
21. The run outputs show the approver, the response (Approve), the outcome and the approval ID. The overview shows an average run duration of 58 seconds.

## Solution Architecture & Technologies

| Component | Role |
|---|---|
| SharePoint Online site (Pedal Paradise) | Hosts the Event Activities list and the attached proposal document |
| Event Activities list | Stores proposals: event name, date, venue, participants, external speaker, budget, proposal, submitted by, approval status |
| Power Automate flow (New Event Activities Flow) | Trigger on item created, approval, condition, Teams post |
| Approvals (Teams and Outlook) | Delivers the Approve or Reject request and records the response |
| Microsoft Teams channel (Alfred Bot Channel, General) | Receives the proposal notification posted by the flow |
| Outlook | Delivers the approval request and the confirmation email |

```mermaid
flowchart LR
    A[New item in Event Activities list] --> B[Start and wait for an approval]
    B --> C[Approver responds in Teams or Outlook]
    C --> D{Outcome equals Approve?}
    D --> E[Post message in Teams channel]
    D --> F[List shows Approved]
```

The branch contents of the condition are not opened in the video, so the diagram shows only what was demonstrated.

## Controls & Validation

- **Human approval:** every proposal waits for a named approver before the outcome is decided.
- **Approve or Reject:** the approval offers both responses, and the flow waits for the first response.
- **Outcome condition:** a condition checks whether the outcome equals Approve.
- **Default status:** new items start as Pending.
- **Audit trail:** the flow run history lists each run, its steps, their duration and the approval outputs, including the approval ID and completion date.
- **Comments:** the Outlook request includes a comments box for the approver.

No input validation rules or error handling were shown.

## Business Value

- Proposals and decisions are kept in one SharePoint list instead of scattered messages.
- Approvers can respond from the tool they already use, Teams or Outlook.
- The team sees new proposals in a Teams channel.
- The run history gives a record of each decision.
- The approval in the demo completed in 36 seconds, and the flow overview showed an average run duration of 58 seconds.

## Skills Demonstrated

- Process analysis and approval workflow design
- Power Automate cloud flow building and testing
- SharePoint list design, including attachments and a people picker
- Teams and Outlook approvals and channel notifications
- Run history review for monitoring

## Future Enhancements

These are potential future enhancements, not existing functionality.

- Show or confirm what the If yes and If no branches do, including a rejection notice to the submitter.
- Make sure the Approval Status column is updated from the flow result. The video does not show which step does this.
- Check duplicate rows. Two similar Bike Safety Inspection Day items appeared in the list, one Pending and one Approved, and the cause was not shown.
- Add input validation for date, participants and budget.
- Convert the proposal field to a file link or attachment reference instead of free text.
- Add reminders or escalation if the approver does not respond.
- Add error handling and failure alerts for the flow.

## Final Summary

Event Proposal Approval and Notification replaces ad hoc proposal handling with a Power Automate flow. A new Event Activities item triggers an approval sent through Teams and Outlook, then a Teams channel post. The list shows the decision, and the run history records the outcome, step results and timing. It gives Pedal Paradise a clear, traceable approval path.

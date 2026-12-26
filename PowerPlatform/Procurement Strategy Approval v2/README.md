# Procurement Strategy Approval v2

A multistage approval workflow for procurement strategy documents, built on SharePoint and Power Automate. Each strategy goes to the manager, then finance, then the board, and the author is told the outcome in Microsoft Teams.

## Project Overview

The project has three parts that work together:

- **SharePoint list (`Procurement_Strategy_Tracker_List`):** stores each strategy, its author, reviewers, document link and current stage.
- **Power Automate flow (Strategy Approval Multistage V2):** starts when a strategy reaches a review stage, requests a decision and moves the strategy on.
- **Approvals, Outlook and Teams:** deliver each request to the approver and the result to the author.

**Use case:** a procurement team that needs every strategy reviewed in the same order, with a clear current stage and a reason for each rejection.

**Main technologies:** SharePoint Online list, Power Automate (cloud flow), Approvals, Outlook, Microsoft Teams.

## Business Problem & Objectives

A procurement strategy needs three separate decisions before it can go to tender. Without a shared process, it is hard to see who has the document, what they decided and what the author should change. The points below describe the objectives the solution addresses.

**Objectives**

- Send each strategy to the manager, finance and the board in a fixed order.
- Stop a strategy from moving forward until the current reviewer approves it.
- Tell the author the outcome of every review, with comments when it is rejected.
- Let a rejected strategy be revised and submitted again.
- Show the current stage of every strategy in one list.
- Avoid sending duplicate requests when an item is edited during a review.

## Solution

Setting a strategy's Current Stage to a review stage starts the flow. The flow handles one stage each time it runs. When a reviewer approves, the flow updates the stage, and that change starts the next run.

**Stages**

| Current Stage | Who decides | If approved | If rejected |
|---|---|---|---|
| Draft / Pending | Nobody yet | - | - |
| Manager Review | Manager | Finance Review | Rejected by Manager |
| Finance Review | Finance | Board Approval | Rejected by Finance |
| Board Approval | Board | Approved | Rejected by Board |

**How each run works**

1. The flow starts when an item in the list is created or modified, and a trigger condition is met.
2. It records the stage in the LastProcessedStage column, so the same stage is not processed twice.
3. A Switch sends the strategy to the matching case: Manager Review, Finance Review or Board Approval.
4. The approver receives a request with the strategy title, ID, author and a link to the document.
5. The flow waits for the response, then checks whether the outcome equals Approve.
6. If approved, it moves the strategy to the next stage. Board approval also fills in the Board Approval Date.
7. If rejected, it sets the matching rejected stage.
8. Either way, it posts a Teams message to the author. A rejection message includes the approver's comments.

**Demo scenario 1: approved at every stage (TEST-001)**

1. The strategy is set to Manager Review, which starts the first run.
2. The manager approves, and the stage changes to Finance Review.
3. Finance approves, and the stage changes to Board Approval.
4. The board approves, and the stage changes to Approved.
5. The author is notified in Teams after each decision.

**Demo scenario 2: rejected, revised and resubmitted (TEST-002)**

1. The strategy is set to Manager Review.
2. The manager rejects it with a comment, and the stage changes to Rejected by Manager.
3. The author receives the outcome in Teams.
4. The strategy is revised and set to Manager Review again.
5. The new request is approved.

## Solution Architecture & Technologies

| Component | Role |
|---|---|
| SharePoint Online list | Stores strategies and their stage. A change to the list starts the flow |
| Power Automate cloud flow | Checks the stage, requests approval, updates the list and notifies the author |
| Approvals | Creates each Approve or Reject request and records the response and comments |
| Outlook | Delivers approval requests by email |
| Microsoft Teams | Delivers approval requests and posts the outcome to the author |

```mermaid
flowchart LR
    D[Draft / Pending] -->|Submit| M[Manager Review]
    M -->|Approve| F[Finance Review]
    F -->|Approve| B[Board Approval]
    B -->|Approve| A[Approved]
    M -->|Reject| RM[Rejected by Manager]
    F -->|Reject| RF[Rejected by Finance]
    B -->|Reject| RB[Rejected by Board]
    RM -->|Revise and resubmit| M
    RF -->|Revise and resubmit| M
    RB -->|Revise and resubmit| M
```

**Not run in the demo:** the Finance and Board reject paths, and the Switch's Default case.

## Controls & Validation

- **Human approval:** a strategy cannot reach the next stage until the current reviewer approves it.
- **Fixed order:** a rejected strategy goes back to the manager, even if finance or the board rejected it.
- **Trigger condition:** the flow starts only for the three review stages, and skips a stage it has already processed. This also stops the flow from starting itself repeatedly.
- **Outcome condition:** each stage checks the outcome of its own approval before it updates the list.
- **Rejection comments:** the approver's comments are sent to the author in Teams.
- **Audit trail:** the flow run history shows each run, its steps and the approval response.

**Trigger condition used**

```text
@and(contains(createArray('Manager Review','Finance Review','Board Approval'),coalesce(triggerOutputs()?['body/field_5/Value'],'')),not(equals(triggerOutputs()?['body/field_5/Value'],triggerOutputs()?['body/LastProcessedStage'])))
```

`field_5` is the internal name of the Current Stage column in this list. It will be different in another list.

**Known limits**

- Each stage sends its request to a fixed approver, because the list stores reviewer names as text.
- Approver comments go to Teams but are not saved in the list.
- An approval request that gets no response times out after 30 days.

## Business Value

- Gives every strategy the same review path, so no stage is missed.
- Shows the current stage of each strategy in one place.
- Lets approvers respond from Outlook or Teams, which they already use.
- Tells authors what to change when a strategy is rejected, so they can revise it and submit again.
- Keeps each approval in its own flow run, so each reviewer has a separate 30-day limit.

## Skills Demonstrated

- Business analysis: turning a three-level review process into clear stages, decisions and outcomes.
- Power Automate: SharePoint triggers, trigger conditions, Switch, approvals, conditions and expressions.
- Process control: preventing duplicate requests and repeated triggers when a flow updates its own list.
- Integration: connecting SharePoint, Approvals, Outlook and Teams in one process.
- Testing: checking both an approval path and a reject, revise and resubmit path with sample records.

## Future Enhancements

These are potential improvements, not current functionality:

- Resubmit automatically after revision, and keep a version history.
- Show the Default case behaviour and add an error message for unexpected stages.
- Run the Finance and Board reject paths in the demo.
- Add reminders and escalation for requests that wait too long.
- Add a dashboard of strategies by stage and approval time.
- Capture reviewer comments back into the list.

## Final Summary

Procurement Strategy Approval v2 is a SharePoint and Power Automate workflow that takes a procurement strategy through manager, finance and board review. Approvers respond in Outlook or Teams, the list always shows the current stage, and the author hears the outcome each time. The demo shows one strategy approved at every stage, and another rejected with a comment, revised, resubmitted and then approved.

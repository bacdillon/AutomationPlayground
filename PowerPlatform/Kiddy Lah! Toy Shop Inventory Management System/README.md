# Kiddy Lah! Toy Shop Inventory Management System

## Project Overview

This project is an inventory management application for Kiddy Lah! Toy Shop. It brings stock records, stock monitoring dashboards and a guided restock request process together in one app. When staff need more stock of an item, they raise a request that moves through defined stages, and an approval flow sends the request to an approver in Microsoft Teams and Outlook before the request is closed.

**Main technologies shown:** Power Apps (model-driven app), Power Automate, Microsoft Approvals (Teams and Outlook), Business Process Flows, native Dataverse charting.

## Business Problem & Objectives

A toy shop needs to know what is in stock, spot items that are running low, and restock them in a controlled way. Without a single place for stock data and requests, low stock can go unnoticed and restock decisions are hard to track.

Objectives shown in the demo:

- Monitor stock by category and by stock status on a dashboard.
- Browse every toy with its price, quantities, supplier, category, items sold and stock status.
- Raise a restock request that follows a clear, staged process.
- Send each request for approval and keep the outcome linked to the item.

## Solution

1. The app opens on a welcome page for Kiddy Lah! Toy Shop that shows the shop's mission.
2. The Inventory Dashboard shows stock across four charts. Board Games lead with 271 items and Soft Toys have the fewest with 36. A status pie shows 17 items in stock, 4 low on stock and 1 out of stock, and further charts show the top 5 items by stock (UNO Flip leads with 95) and the number of items per category.
3. The Active Inventories list shows every toy with price, current and initial quantity, supplier, category, items sold and stock status (22 rows).
4. A chart is turned on beside the list using the Quick Stock Status Overview. Selecting the low-stock slice filters the list to 4 items, including the LEGO Marvel Iron Man Mech with only 2 left.
5. The Iron Man Mech record shows 40 initially, 38 sold and 2 left, so its status is Low on Stock. It is supplied by LEGO Group at $49.90.
6. Under Tracking Inventory Requests, which is empty, a new request is started. It follows four stages: Request, Approval, Inventory Check & Stock Update, and Request Closure.
7. The item is picked and its details fill in automatically. The request is for 12 units, dated 3/1/2026, for a bundle promotion, with the remark Franchise Promo. The approver is the Manager and the status starts as Pending. The request is then saved.
8. At the Approval stage, Run Flow starts the BPF Request Inventory Workflow in Power Automate, with a comment added. The process then moves to the Inventory Check & Stock Update stage.
9. The approver receives the request in Microsoft Teams Approvals, and the same request arrives by email in Outlook with Approve and Reject buttons. The approver clicks Approve with the comment "approved", and Teams then shows the final status Approved.
10. In the app the request reaches Request Closure and Finished is clicked. The status shows Approved at 11:13 AM, and the whole process took about a minute.
11. The Inventory Request Dashboard shows this one request for the Iron Man Mech with the reason Bundle promotion.
12. In Power Automate the run history shows the run succeeded in 56 seconds. The flow is triggered by the process step, starts and waits for an approval, and a condition checks the outcome. The outcome was true, so the If yes branch updated the Dataverse rows.
13. Reopening the Iron Man Mech record, its Inventory Request tab lists the request: 12 units for a bundle promotion, approved on 3/1/2026 at 11:13 AM.

## Solution Architecture & Technologies

| Component | Role |
|---|---|
| Power Apps (model-driven app) | Inventory Management System App with welcome page, dashboards, views and forms |
| Native Dataverse charting | Inventory Dashboard, Quick Stock Status Overview and Inventory Request Dashboard |
| Business Process Flows | Four-stage restock request process |
| Power Automate | BPF Request Inventory Workflow that starts the approval and updates the data |
| Microsoft Approvals (Teams and Outlook) | Approver receives and answers the request |
| Dataverse | Appears to store the records, since the flow updates Dataverse rows |

```mermaid
flowchart LR
    A[Inventory dashboard and list] --> B[New Inventory Request]
    B --> C[Business process flow]
    C --> D[Power Automate approval flow]
    D --> E[Teams and Outlook approval]
    E --> F[Request closed and linked to item]
```

The data model and the full flow configuration are not shown beyond the run history, so they are not described further here.

## Controls & Validation

- A guided four-stage process makes every request follow the same path.
- Each request needs an approval from the Manager before it is closed.
- The approver can answer from Teams or Outlook, and can add a comment.
- Flow run history shows the run result and its duration, and a condition checks the approval outcome.
- The final request is linked to the item record, which keeps a trail of what was asked and approved.

## Business Value

- One app for stock monitoring and restock requests.
- Low-stock items are easy to find from the dashboard and filtered list.
- Approvals happen where the approver already works, in Teams or Outlook.
- The shown request completed in about a minute and stays linked to the item.

## Skills Demonstrated

- Building a model-driven Power Apps solution on Dataverse.
- Designing dashboards and charts for stock monitoring.
- Modelling a staged business process with a business process flow.
- Building approval workflows with Power Automate, Teams and Outlook.
- Reading flow run history to confirm what happened.

## Future Enhancements

These are potential future enhancements, not current functionality.

- Create restock requests automatically when an item falls to a low-stock threshold.
- Update the item's current quantity automatically once a request is approved and received.
- Add a rejection path, with a notification to the requester.
- Show request status on the Inventory Dashboard for all open requests.
- Add supplier notification or purchase order creation after approval.

## Final Summary

Kiddy Lah! Toy Shop Inventory Management System removes guesswork from restocking. A Power Apps model-driven app shows stock in dashboards and views, so low-stock toys stand out. Staff raise a restock request that follows a four-stage process, and a Power Automate flow sends it for approval in Teams and Outlook. The approved request stays linked to the item, giving the shop a clear, trackable restock record.

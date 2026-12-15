# Medical Equipment Maintenance and Calibration Tracker

A small asset management solution that tracks maintenance and calibration dates for clinical equipment, shows what needs attention on a web dashboard, and uses a UiPath robot to email the team about overdue items.

## Project Overview

The project has two parts that work together:

- **CMMS dashboard (Streamlit):** a browser app called "Medical Equipment Maintenance & Calibration Tracker" with a dashboard, a schedule overview, a View Equipment inventory (cards or table) and pages to add and update equipment.
- **Alert automation (UiPath):** a workflow named "Track equipment maintenance schedules" that reads the equipment records, checks each row against today's date, and sends an Outlook email for each overdue item.

**Use case:** keeping medical devices such as the Injector Pump, Infusion Pump, Ventilator and Portable X-Ray Unit on their maintenance and calibration schedules.

**Main technologies shown:** UiPath Studio, CMMS equipment dashboard (web-based), UiPath Excel Activities, UiPath Mail Activities, Outlook, HTML email template, date and time comparison logic, Python (Streamlit), SQLite.

## Business Problem & Objectives

Clinical equipment needs regular maintenance and calibration. When due dates live in a spreadsheet or a database, overdue items are easy to miss until someone checks the list. The demo does not show the previous manual process, so the points below describe the objectives the solution addresses.

**Objectives**

- Give one clear view of equipment status, with overdue and soon-to-be-due items first.
- Detect overdue maintenance and calibration automatically.
- Notify the team by email, naming the overdue item and including the equipment details needed to act.

## Solution

**End-to-end workflow**

1. Equipment records are held with ID, name, location, serial number, manufacturer, last maintenance, next maintenance, status, calibration due date and notes.
2. The Streamlit dashboard summarises the fleet: 14 devices, 7 due within 30 days (3 maintenance, 4 calibration) and 3 overdue items (1 maintenance, 2 calibration).
3. A report date box lets the user calculate due dates as of another day. It defaults to today.
4. A "Needs attention" list shows the earliest due dates first, for example the Injector Pump (RAD-009) with maintenance due 01 Dec 2026, marked "Overdue 14 d".
5. A Schedule overview section charts maintenance and calibration due by month and shows the split of Active and In Use devices.
6. The UiPath workflow reads the equipment Excel file and loops through each row.
7. For each row it converts the Next Maintenance and Calibration Due values into dates and checks them against today's date with an If condition.
8. When a date has passed, the robot uses Outlook to send an email for that equipment, with the body built from an HTML template file. Otherwise it writes a message to the log. The debug run in the demo finished in about 16 seconds.
9. Two alert emails arrive, each with a subject that names the overdue item and its date:
   - `RAD-014 - Calibration expired 08-Dec-2026`
   - `RAD-009 - Maintenance expired 01-Dec-2026 | Calibration expired 10-Dec-2026`
10. Each email body lists the full equipment record and notes, for example "OVERDUE: PM was due 1-Dec-26, pressure calibration due 10-Dec-26. Tag out of use until done."
11. Back in the app, the View Equipment page can be filtered by status and set to "Overdue only", which returns the same two devices (2 of 14) as cards or as a table, with a CSV download.

## Solution Architecture & Technologies

| Component | Role |
|---|---|
| Streamlit app (Python) | Dashboard, schedule charts, equipment inventory, filters, CSV download, add and update pages |
| SQLite database | Equipment data store for the app (visible in the app code) |
| Excel workbook | Equipment file opened and read by the UiPath workflow |
| UiPath Studio | Reads rows, converts dates, applies the overdue check, sends emails. Dependencies shown: UiPath.Excel.Activities, UiPath.Mail.Activities, UiPath.System.Activities |
| HTML template file | Provides the layout of the alert email body (the full file name is not fully visible in the demo) |
| Microsoft Outlook | Sends the alert emails through a Desktop Outlook activity |

```mermaid
flowchart LR
    A[Equipment records] --> B[Streamlit dashboard]
    C[Excel workbook] --> D[UiPath workflow]
    D --> E{Date passed?}
    E -- Yes --> F[Outlook alert email]
    E -- No --> G[Log message]
    H[HTML template] --> F
```

**Not shown:** how the Excel workbook and the SQLite database are kept in sync, and whether the robot runs on a schedule. In the demo the workflow is started manually.

## Controls & Validation

Only a few controls are visible in the demo:

- **Business rule:** an email is sent only when the date check in the If condition is met.
- **Date handling:** the date values are converted to dates before they are compared.
- **Clear alerts:** the subject names which date is overdue, so the reader knows whether it is maintenance, calibration or both.
- **Run visibility:** the output panel logs each run step, including the Outlook send and the total run time.
- **Human action:** the email asks the team to acknowledge receipt and schedule the work. Acknowledgement tracking is not shown.
- The workflow has no retries, approvals or exception handling that were visible.

## Business Value

- Overdue maintenance and calibration is surfaced automatically instead of relying on someone to review a list.
- The dashboard and the emails show the same devices, so the team sees one consistent picture.
- Each email carries the equipment ID, location, serial number, dates and notes, so the recipient can act without looking the record up.
- A simple, low-cost build that combines a Python app with an RPA robot and existing Outlook and Excel tools.

## Skills Demonstrated

- Business analysis: turning a maintenance scheduling need into a dashboard and an alerting process.
- Python and Streamlit app development with a SQLite data store.
- UiPath workflow design: Excel reading, loops, date conversion, conditions, HTML email templates and Outlook email.
- Debugging and reading run output in UiPath Studio.
- Data presentation: status KPIs, schedule charts, filtered tables and CSV export.

## Future Enhancements

These are potential improvements, not current functionality:

- Show dates in the email table without the 00:00:00 time portion, and in a clearer format. They currently appear as month/day/year with a time, for example 12/01/2026 00:00:00.
- Update the email introduction. It says "upcoming or overdue", but the demo sends emails for overdue items only.
- Send a single summary email listing all overdue items, and consider early warnings for items due soon.
- Run the workflow on a schedule and send to a maintenance team mailbox.
- Use one shared data source for the app and the robot.
- Add error handling and track acknowledgement of alerts.

## Final Summary

The Medical Equipment Maintenance and Calibration Tracker combines a Streamlit dashboard with a UiPath and Outlook alert robot. It highlights overdue and upcoming maintenance and calibration, and emails the team subjects that name the overdue item, with full equipment details. The demo shows two overdue devices flagged consistently in both the app and the inbox, with a few small date-format improvements still to make.

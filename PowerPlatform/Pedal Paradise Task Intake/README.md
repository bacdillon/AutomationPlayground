# Pedal Paradise Task Intake

A Power Apps canvas app, built by prompting Claude to write the screen as YAML, that lets staff of a cycling business describe tasks that slow the team down and saves each submission to a SharePoint list.

## Project Overview

The project has three parts that work together:

- **AI-assisted build:** a prompt in Claude asks for the YAML of a modern Power Apps page that collects task information and patches it onto a Microsoft list named `CustomerIntake`. The prompt lists each question with its SharePoint column name and type.
- **Power Apps canvas app ("Pedal Paradise Task Intake"):** an intake screen with a five-question form, and a records screen that lists what has been submitted.
- **SharePoint list ("Customer Intake List"):** the data store on the Pedal Paradise team site, where each submission appears as a new row.

**Use case:** helping a cycling business find tasks worth streamlining or automating by capturing what the task is, how many hours it takes each week, and whether it is repetitive and follows a logical process.

**Main technologies shown:** Claude, Power Apps Studio (canvas app), Power Apps YAML (code view), Visual Studio Code, SharePoint Online list, Microsoft Power Fx patching (as described in the prompt).

## Business Problem & Objectives

Before a team can decide what to automate, it needs a consistent picture of the work people do and how much time it takes. The demo does not show how this information was collected before, so the points below describe the objectives the solution addresses.

**Objectives**

- Capture task details in one consistent, easy-to-complete form.
- Record the facts that matter for automation: weekly hours, how repetitive the task is, and whether it follows a logical process.
- Ask for the detailed steps only when they are relevant, so the form stays short.
- Store every submission in SharePoint and let the team review the results in the app.

## Solution

**End-to-end workflow**

1. The demo opens on the Pedal Paradise SharePoint team site, which lists upcoming events and has a Customer Intake List in the left navigation.
2. In Claude, a prompt asks for the YAML code of a Power Apps page that saves a user's answers to the `CustomerIntake` list. It names each field and column type: Description (multi-line text), WeeklyHours (number), Repetitive (choice), LogicalProcess (yes/no) and RepetitiveProcessDescription (multi-line text). It asks for a modern, sleek design, and for the logical process question to be a checkbox that reveals the next field when ticked.
3. Claude checks current control versions, creates a file named `CustomerIntakeScreen.pa.yaml` and describes the result as a centered white card with rounded corners on a light page.
4. In Power Apps Studio, the "View code" option on the screen shows the YAML for the intake screen and then the records screen, including the title "Pedal Paradise Task Intake" and the subtitle "Tell us about a task that slows the team down so we can look at streamlining it. Fields marked * are required."
5. The same YAML opens in Visual Studio Code, with one file for the intake screen (`IntakeScreen.pa.yaml`) and one for the records screen (`RecordsScreen.pa.yaml`).
6. Back in Studio, the records screen lists two existing submissions.
7. The same two records appear in the SharePoint list, Customer Intake List.
8. The intake form is then previewed. It starts empty, with four visible questions.
9. A user enters a worked example: "Process cycling event registrations and send confirmation emails to riders" as the description.
10. The user enters 8 hours a week and chooses Yes for "Is it repetitive?" from a dropdown of Yes, No or Sometimes.
11. Ticking "Yes, it follows clear, consistent steps" reveals a fifth, required question, "Describe the repetitive process".
12. The user enters the steps: "Export registrations from the online form, check payment received, assign bib number, update the participant list in Excel, send confirmation email with race pack details." and selects Submit.
13. The Submit button shows "Submitting..." with the buttons disabled, then a green banner reads "Thanks! Your intake has been submitted."
14. The View records screen now shows three records and 15 total hours per week (8 + 4 + 3), with a search box for descriptions. Each record shows its hours, repetitive answer, logical process answer and submission date (22 Oct 2026).
15. The new record also lists its process steps. The other two show "No defined process recorded".
16. In SharePoint, the Customer Intake List now has the new row: Weekly Hours 8, Repetitive "Yes", Logical Process ticked and the repetitive process description filled in.

## Solution Architecture & Technologies

| Component | Role |
|---|---|
| Claude | Generates the YAML for the intake screen from a written prompt that lists the fields, types and design goals |
| Power Apps Studio (canvas app) | Hosts the "Pedal Paradise Task Intake" app, with an intake screen and a records screen, and lets the YAML be viewed and pasted |
| Power Apps YAML | Text definition of the screen: controls, layout, labels, colours and properties |
| Visual Studio Code | Used to open and read the generated `.pa.yaml` files |
| SharePoint list | "Customer Intake List" on the Pedal Paradise team site, with columns Description, Weekly Hours, Repetitive, Logical Process and Repetitive Process Description |

```mermaid
flowchart LR
    A[Prompt in Claude] --> B[Generated YAML]
    B --> C[Power Apps canvas app]
    D[User] --> C
    C --> E[SharePoint list]
    E --> C
```

**Not shown:** the Power Fx formulas that patch the list, how the app connects to SharePoint, and the licence used. The demo does not show whether the app was shared or published to other users. The app is shown in Power Apps Studio preview.

## Controls & Validation

Only a few controls are visible in the demo:

- **Required fields:** the description, weekly hours, repetitive choice and process description are marked with an asterisk as required.
- **Conditional field:** the process description question appears only when the logical process box is ticked.
- **Controlled choices:** the repetitive question is a dropdown with Yes, No and Sometimes, and the hours field is a number input.
- **Submission feedback:** the Submit button shows "Submitting..." and a confirmation banner appears afterwards.
- **Reset option:** a Clear button is available on the form.
- No approvals, error messages or retry handling were visible.

## Business Value

- Gives a business a simple, structured way to collect candidate tasks for automation from the people who do the work.
- Captures weekly hours, so tasks can be compared by time spent. The records screen totals them (15 hours a week across three tasks in the demo).
- Keeps the data in SharePoint, where the team can sort, filter and review it with tools it already uses.
- Shows a practical, quick way to produce a clean app screen by describing it to an AI assistant instead of building every control by hand.

## Skills Demonstrated

- Business analysis: turning a process discovery need into a short intake form with the right questions.
- Prompt writing: describing fields, column types, conditional behaviour and design goals clearly enough for Claude to generate a working screen.
- Power Apps canvas app work: reading and using YAML, form controls, a records list with search, and SharePoint integration.
- Reviewing generated code in Visual Studio Code and Power Apps Studio.
- Testing the solution end to end, from the form through to the SharePoint list.

## Future Enhancements

These are potential improvements, not current functionality:

- Keep the New intake and View records buttons fixed above the form. When the form is scrolled, they overlap the page title and subtitle.
- Show the process description in SharePoint list views by default. The column heading is truncated and the earlier records have empty Logical Process and process description values.
- Add a way to edit or delete a submission from the app.
- Add a status or priority column so the team can track which tasks are reviewed, approved or automated.
- Estimate an automation score from weekly hours, repetitiveness and logical process answers to help rank tasks.

## Final Summary

Pedal Paradise Task Intake is a Power Apps canvas app, built from Claude-generated YAML, that captures tasks a cycling business could streamline. Users describe a task, its weekly hours and whether it is repetitive, with extra detail only when needed. Submissions are saved to a SharePoint list and shown in the app. The demo proves the full path from prompt to working form to stored records.

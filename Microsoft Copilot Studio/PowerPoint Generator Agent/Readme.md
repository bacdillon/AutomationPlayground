# PowerPoint Generator Agent

## Project Overview

PowerPoint Generator Agent is a Microsoft Copilot Studio agent that creates PowerPoint files, such as certificates of completion, from a chat request. A user describes the certificate they need, or attaches a student list in Students.xlsx, and the agent calls a flow named Generate New Certificate to produce each file and return a download link in the chat.

**Main technologies shown:** Microsoft Copilot Studio, Claude Sonnet 4.6, Copilot Studio agent flow (Generate New Certificate), PowerPoint, Excel (Students.xlsx), SharePoint (file path returned by the flow).

## Business Problem & Objectives

Training teams often prepare certificates one at a time by editing a presentation template by hand, which is repetitive and easy to get wrong when many students complete a course.

Objectives shown in the demo:

- Create a certificate of completion from a plain-language request.
- Generate certificates for several students from one attached Excel list.
- Hand the finished files back to the user in the same chat.

## Solution

1. The user opens the agent in the Copilot Studio test pane. The overview shows the agent description and the Claude Sonnet 4.6 model.
2. The user asks for a certificate for Nellie Nam for AB-730 Microsoft 365 for Business Users, instructed by Dr. Julien Bashir.
3. The agent runs the Generate New Certificate flow with three inputs: Course Name, Instructor Name and Student Name.
4. The flow completes in about four seconds and returns a full path as its output.
5. The agent replies with the student, course and instructor, plus a Download Certificate link.
6. The downloaded file opens in PowerPoint as a Copilot Academy certificate of completion showing the student name, course, instructor and completion date.
7. For a bulk request, the user types "Create a new certificate for the students." and attaches Students.xlsx.
8. The agent runs the flow once per student. Five runs appear in the flow panel, each completing in roughly three seconds.
9. The agent confirms that all five certificates were generated and lists them in a table with student, course, instructor and a download link: Ethan Tan, Chloe Lim, Daniel Wong, Sophia Lee and Ryan Koh.
10. The certificates download to the Downloads folder, and opening one shows the certificate for Chloe Lim.

## Solution Architecture & Technologies

| Component | Role |
|---|---|
| Microsoft Copilot Studio | Hosts the agent and its test chat |
| Claude Sonnet 4.6 | Model used for reasoning and responding |
| Agent flow: Generate New Certificate | Takes course, instructor and student name and returns the file path |
| PowerPoint | Format of the generated certificate |
| Excel (Students.xlsx) | Student list attached for the bulk request |
| SharePoint | Location of the output file, based on the returned path and the agent description |

```mermaid
flowchart LR
    A[User request in chat] --> B[Copilot Studio agent]
    B --> C[Generate New Certificate flow]
    C --> D[PowerPoint certificate file]
    D --> E[Download link in chat]
    F[Students.xlsx] --> B
```

The template itself and the internal steps of the flow are not opened in the video, so they are not described here.

## Controls & Validation

- The flow has defined inputs (course, instructor, student name), so each certificate is built from explicit values.
- The flow panel shows a status for each run, such as Working and Completed, with run durations.
- The agent summarizes the result and gives a download link for every certificate.
- No approval step, error handling or audit trail is shown in the video.

## Business Value

- Replaces manual editing of a template with a chat request.
- Handles one certificate or a whole class from a single Excel list.
- Gives users the finished files straight away, with consistent wording and layout.

## Skills Demonstrated

- Building and testing agents in Microsoft Copilot Studio.
- Connecting an agent to a flow with typed inputs and outputs.
- Document generation from structured data.
- Handling file attachments for batch processing.
- Designing a simple conversational experience for non-technical users.

## Future Enhancements

These are potential future enhancements, not current functionality.

- Show or document the template and the flow steps, and validate the Excel columns before processing.
- Add confirmation and error messages for missing or duplicate student rows.
- Return one combined download or a zipped set for large classes.
- Make the results table easier to read in a narrow chat pane, where names and headers wrap.
- Add an approval step or logging of who generated which certificate.

## Final Summary

PowerPoint Generator Agent removes the manual effort of preparing certificates. A user asks in chat, or attaches an Excel student list, and a Microsoft Copilot Studio agent running Claude Sonnet 4.6 calls a flow that creates a PowerPoint certificate for each student. The agent returns download links in the same conversation, giving training teams consistent certificates quickly and with far less repetitive work.

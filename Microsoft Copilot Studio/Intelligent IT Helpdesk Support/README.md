# Intelligent IT Helpdesk Support (AI Agent)

## Project Overview

Intelligent IT Helpdesk Support is a conversational AI agent, built in Microsoft Copilot Studio, that helps employees check the status of their IT helpdesk tickets without contacting the service desk. The user identifies themselves by email, gives an incident number, and the agent returns the ticket's status, priority, dates and description from ServiceNow. It also answers questions from the user's profile and replies in the user's own language.

In the demo, a user named David Miller chats in German and asks about incident INC0009009.

**Main technologies shown:** Microsoft Copilot Studio (agent overview page and test chat), the GPT-4.1 (Default) model, ServiceNow (incident lookup), automatic language detection. The agent description also refers to knowledge articles on company policies, HR procedures and common IT issues. The video does not open the Knowledge or Tools pages, so how the ServiceNow connection and the knowledge sources are configured is not shown.

## Business Problem & Objectives

Employees often contact the IT service desk just to ask where their ticket stands. The video does not show the manual process, but the agent suggests the aim is to reduce these routine enquiries and give staff an instant, self-service answer.

**Objectives**

- Let employees check the status of an IT ticket (incident) in a chat.
- Identify the user by the email address registered in ServiceNow.
- Return clear ticket details: status, priority, dates and description.
- Answer follow-up questions, such as the ticket category and the user's department.
- Give information on company policies, HR procedures and common IT issues from knowledge articles.
- Reply in the language the user writes in.

## Solution

The agent is shown on its Copilot Studio overview page and then tested in the test chat. It identifies the user, asks for an incident number and answers the follow-up questions.

**End-to-end workflow**

1. Introduction: the agent checks the status of IT helpdesk tickets in ServiceNow, answers questions about company policies, and replies in the user's own language.
2. The agent overview page in Copilot Studio shows the agent's name, Intelligent IT Helpdesk Support, and its description: it helps users check their IT tickets and gives information from knowledge articles on company policies, HR procedures and common IT issues. The page also shows the Analytics section, which reads 0 conversation sessions.
3. The agent runs on the GPT-4.1 (Default) model and detects the user's language automatically.
4. In the test chat, the agent introduces itself and asks for the email address registered in ServiceNow.
5. The user answers in German with the email address of David Miller, and the agent thanks him by name.
6. Because the user wrote in German, the agent switches to German. It confirms the email was recognised and asks how it can help: ticket status, IT or HR policies, or an IT problem.
7. David asks, in German, for the status of his ticket.
8. The agent asks for the incident number, in the format INC followed by seven digits.
9. He gives the number INC0009009.
10. The agent looks it up in ServiceNow. The ticket is active, with status New and low priority. It was opened on 30 August 2018 and last updated on 12 December 2018.
11. The problem described is that he cannot access a shared folder and needs access granted. The ticket is being worked on.
12. Next, David asks which category the ticket belongs to. The agent answers: Inquiry / Help.
13. Finally, he asks which department he is in, according to his user profile.
14. The agent replies that his profile places him in Product Management.
15. Summary: the agent identifies the user by the ServiceNow email, looks up ticket status and details, answers profile and policy questions, and replies in the user's language.

## Solution Architecture & Technologies

| Component | Role |
|---|---|
| Microsoft Copilot Studio | Hosts the agent, its overview page and the test chat |
| GPT-4.1 (Default) model | Reasons about the request and writes the replies |
| ServiceNow | Holds the registered email address and the incident record that the agent reads; the connection itself is not shown |
| Knowledge articles (company policies, HR procedures, common IT issues) | Named in the agent description as a source of answers; not opened in the video |
| Automatic language detection | Lets the agent reply in the user's language (German in the demo) |

```mermaid
flowchart LR
    A[User chats with the agent] --> B[Agent asks for registered email]
    B --> C[Agent asks for incident number]
    C --> D[Ticket details from ServiceNow]
    D --> E[Follow-up: category and department]
```

The video does not show how the ServiceNow connection is built, so the diagram shows only the behaviour seen in the chat.

## Controls & Validation

- **Identification first:** the agent asks for the registered email before answering and confirms it was recognised.
- **Format guidance:** the agent tells the user that an incident number is INC followed by seven digits.
- **Language handling:** the agent detects German and continues in German.
- **Answers tied to the record:** the status, priority, dates and description follow the ServiceNow incident.

No authentication beyond the email, handling of an unknown email or incident, or audit logging was shown.

## Business Value

- Employees get ticket status instantly, without waiting for the service desk.
- Routine status enquiries can be answered by the agent.
- Replies in the user's language make the service easier to use for a mixed workforce.
- The same chat can answer profile questions such as the user's department.

## Skills Demonstrated

- Business analysis of IT service desk enquiries
- Conversational AI agent design in Microsoft Copilot Studio
- ServiceNow incident lookup from an agent
- Multilingual conversation design

## Future Enhancements

These are potential future enhancements, not existing functionality.

- Verify the user more strongly than by email alone.
- Show how a wrong email or an unknown incident number is handled.
- Let the user raise a new ticket or add a comment from the chat.
- Demonstrate a policy or HR answer from the knowledge articles. The summary mentions policy questions, but the chat shows only ticket and profile questions.
- Use a more recent ticket in the demo. The example ticket dates from 2018.
- Add reporting on how many enquiries the agent answers.

## Final Summary

Intelligent IT Helpdesk Support is a Copilot Studio agent that lets employees check their IT tickets in a chat. It identifies the user by email, looks up the incident in ServiceNow, and answers follow-up questions about category and department. It replies in the user's own language, so routine status enquiries no longer need the service desk.

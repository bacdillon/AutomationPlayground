# Dataverse Knowledge Agent

## Project Overview

A Microsoft Copilot Studio agent named **Dataverse Knowledge** that answers business questions in plain language, using Microsoft **Dataverse** tables as its knowledge source. It reads the **Account** and **Contact** tables and replies with a short answer and a reference to the table it used. The agent runs on the **GPT-4.1 (Default)** model.

The demo is aimed at business users who want quick answers about customers without searching tables or building reports. It follows one test conversation in Copilot Studio's "Test your agent" panel, using Dataverse sample data.

**Watch the demo:** [Dataverse Knowledge Agent video](Dataverse_Knowledge_Agent_Demo.mp4) (male voice-over, with captions and transcript)

## Business Problem & Objectives

Customer details such as the largest account, its address and its primary contact sit in Dataverse tables, and finding them normally means opening the tables or asking someone who knows the data. The demo does not describe the previous process, so this is the likely pain point it addresses.

Objectives shown in the build:
- Let users ask questions about accounts and contacts in everyday language.
- Answer from structured Dataverse records, and show which table the answer came from.
- Keep context, so follow-up questions work without repeating the account name.

## Solution

1. The agent is created in Copilot Studio with the name Dataverse Knowledge and a description saying it uses the Dataverse Account and Contact tables as a knowledge source for business-related queries.
2. The model is set to GPT-4.1 (Default).
3. Five instructions guide the agent: use the Account and Contact tables as the primary knowledge source, retrieve accurate data from indexed table records, keep context across multiple questions, use column descriptions, synonyms and glossary definitions to understand business terminology, and give clear, concise, data-driven answers.
4. In the test panel the user asks **"who is our largest account?"**. The agent searches its knowledge sources and answers **Fourth Coffee (sample)**, with a base annual revenue of $100,000.00, and cites the Account table.
5. **"What is their address?"** returns 5009 Orange Street, Renton, TX 20175, U.S., so the agent kept the context of the account.
6. **"Who is the primary contact for that account?"** returns **Yvonne McKay (sample)**, with an email address, business phone 555-0100 and job title Purchasing Manager.
7. **"What is her job title?"** returns Purchasing Manager, and a closing "okay, got it" receives a polite reply.

## Solution Architecture & Technologies

| Component | Role |
|---|---|
| Microsoft Copilot Studio | Builds, configures and tests the agent |
| GPT-4.1 (Default) model | Reasons over the question and writes the answer |
| Microsoft Dataverse (Account and Contact tables) | Knowledge source holding the business records |
| Knowledge retrieval | Searches indexed table records and returns a table reference with each answer |
| Test your agent panel | Runs the demo conversation |

```mermaid
flowchart LR
    A[User question] --> B[Copilot Studio agent]
    B --> C[Search knowledge sources]
    C --> D[(Dataverse Account and Contact tables)]
    D --> E[Answer with table reference]
    E --> A
```

The opening graphic shows Dataverse at the centre of the Microsoft Power Platform, linked to Power Apps, Power BI, Power Automate and Copilot Studio. The demo does not show how the tables were added as knowledge, so that setup is not described here.

## Controls & Validation

- **Grounded answers:** each answer shows a reference to the Account table.
- **Defined scope:** the instructions limit the agent to the Account and Contact tables as its primary source.
- **Context handling:** follow-up questions are resolved using the earlier conversation.
- The demo shows only successful questions, so behaviour for unknown accounts, ambiguous questions or restricted data is not shown. Dataverse security roles and data permissions were not demonstrated.
- The agent was tested in the test panel only, and publishing and channels were not shown.

## Business Value

- Business users get answers about accounts and contacts without opening tables.
- Follow-up questions feel natural, because the agent keeps context.
- Answers show where the data came from, which helps users trust and check them.
- Reusing existing Dataverse data avoids building a separate knowledge base for these questions.

## Skills Demonstrated

- Copilot Studio agent design: description, model choice and instructions
- Using Dataverse tables as a knowledge source
- Writing instructions for grounded, context-aware answers
- Testing an agent with realistic multi-turn conversations
- Microsoft Power Platform knowledge

## Future Enhancements

These are potential ideas, not features of the current build:
- Add more Dataverse tables, such as opportunities and cases.
- Test and document how the agent handles unknown or ambiguous questions.
- Review Dataverse security roles so each user only sees permitted records.
- Publish the agent to Teams so business users can use it.
- Add an evaluation test set to track answer accuracy over time.

## Final Summary

Dataverse Knowledge is a Copilot Studio agent that lets business users ask plain-language questions about customers. It reads the Dataverse Account and Contact tables, answers with a table reference, and remembers context across follow-ups, such as the largest account, its address and its primary contact. It shows how existing Dataverse data can become a simple conversational assistant.

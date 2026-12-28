# Holland America Deck Plans Agent

## Project Overview

A Microsoft Copilot Studio agent named **Holland America Deck Plans** that answers cruise guests' questions about ship deck layouts in plain language. It looks up cabins, venues and routes from official deck plan sources, and shows a reference for each answer. The agent runs on the **GPT-4.1 (Default)** model.

The demo is aimed at guests planning a cruise or finding their way around a ship. It follows one test conversation about the Rotterdam in Copilot Studio's "Test your agent" panel.

**Watch the demo:** [Holland America Deck Plans Agent video](Holland_America_Deck_Plans_Agent_Demo.mp4) (male voice-over, with captions and transcript)

## Business Problem & Objectives

Deck plans show where cabins, restaurants, lounges, pools and entertainment venues are, but reading them takes time, and each ship has its own design. The agent's description says the plans help guests choose staterooms, find amenities and navigate the ship, which is the pain point the demo addresses.

Objectives shown in the build:
- Answer deck layout questions for Holland America ships in everyday language.
- Explain cabin types and where they are, and help guests choose staterooms by preference.
- Describe public spaces such as pools, restaurants, theaters and lounges by deck.
- Differentiate between ship classes.

## Solution

1. The agent is set up in Copilot Studio with a description of Holland America Line's deck plans and the GPT-4.1 (Default) model.
2. Its instructions tell it to answer deck layout questions, explain cabin types and locations (for example Oceanview, Verandah, Suites), guide guests to ideal staterooms by preference, provide details about public spaces by deck, differentiate between ship classes, and offer general cruise tips (the last lines were partly cut off in the recording).
3. In the test panel the user asks **"which deck is the casino on the Rotterdam?"**. The agent answers "Based on official sources": the casino is on the **Promenade Deck (Deck 3)**, with a gaming lounge, and it lists other venues on that deck, with a reference.
4. **"How do I get to the sport court from there?"** is answered with step by step directions: the sport court is on the **Sun Deck (Deck 12)**, so guests take the elevator or stairs up and follow the signs, with tips about the elevators and stairs. The agent kept the casino as the starting point.
5. **"What is the closest bar to the Sea View Pool?"** is answered at the end of the demo: the **Sea View Bar**, next to the pool on the **Lido Deck (Deck 9)**, with two references.
6. **"Is room VC6154 a handicap accessible room?"** returns that VC6154 is a Category VC Verandah Stateroom on the **Mozart Deck**, that it is **not** a handicap accessible room, and that accessible staterooms are listed in the deck plan legend. Two references are cited.

## Solution Architecture & Technologies

| Component | Role |
|---|---|
| Microsoft Copilot Studio | Builds, configures and tests the agent |
| GPT-4.1 (Default) model | Reasons over the question and writes the answer |
| Official deck plan sources (knowledge) | Provide deck, venue and cabin information, shown as references such as "Rotterdam Cabin VC6154" and "Sea View Bar" |
| Test your agent panel | Runs the demo conversation |

```mermaid
flowchart LR
    A[Guest question] --> B[Copilot Studio agent]
    B --> C[Search knowledge sources]
    C --> D[(Official deck plan sources)]
    D --> E[Answer with references]
    E --> A
```

The demo does not show how the knowledge sources were added or whether they are websites or files, so that setup is not described here.

## Controls & Validation

- **Sourced answers:** answers are labelled "Based on official sources" and carry references.
- **Defined scope:** the instructions limit the agent to Holland America deck layout questions.
- **Context handling:** the follow-up about the sport court relied on the earlier casino answer.
- **Honest negative answer:** the agent said room VC6154 is not accessible rather than guessing.
- Only a few questions were tested, so behaviour for unknown ships, rooms or out-of-scope questions is not shown, and the agent was tested in the test panel only.

## Business Value

- Guests get quick answers about venues, routes and cabins without reading deck plans.
- Follow-up questions work naturally, because the agent keeps context.
- References let guests check each answer against the source.
- One agent can cover many ships and cabin questions without extra staff time, though only the Rotterdam was shown.

## Skills Demonstrated

- Copilot Studio agent design: description, model choice and instructions
- Grounding an agent in knowledge sources
- Writing instructions for a focused, domain-specific assistant
- Testing with realistic multi-turn conversations
- Designing guest-facing conversational experiences

## Future Enhancements

These are potential ideas, not features of the current build:
- Test more ships and ship classes, and unknown rooms or ambiguous questions.
- Add a clear fallback message when the knowledge sources do not have an answer.
- Return a link to the deck plan itself, or a picture of the deck.
- Add an accessibility helper that lists accessible staterooms on request, as the agent offered.
- Publish the agent to a guest-facing channel.
- Keep the replies shorter, because some answers were long for a chat window.

## Final Summary

Holland America Deck Plans is a Copilot Studio agent that helps cruise guests understand ship layouts through simple questions. It answers from official deck plan sources, remembers context across follow-ups, and cites references, such as the Rotterdam's casino deck, directions to the sport court and whether a stateroom is accessible. It shows how a deck plan can become a friendly guest assistant.

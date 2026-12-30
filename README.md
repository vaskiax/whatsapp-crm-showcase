# WhatsApp CRM

English | [Español](README.es.md)

**A shared WhatsApp inbox with an AI assistant, built for a travel agency.**

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/crm-en-dark.svg"><img src="assets/crm-en-light.svg" width="100%" alt="A shared WhatsApp inbox with an AI assistant, built for a travel agency"></picture>

> The source code is private. This page explains the project without client data or infrastructure details.

A travel agency was receiving its advertising leads on several personal phones. This CRM brings them into one WhatsApp number with a shared inbox that feels like WhatsApp and works on a phone. An AI assistant that knows the agency's real catalogue gives the first answer, then hands the conversation to a sales advisor.

It is deployed and was verified end to end over real WhatsApp: a voice note comes in, gets transcribed, the assistant answers from the catalogue and attaches the right PDF, and an advisor continues from the console.

## How it works

```mermaid
flowchart LR
    WA["WhatsApp"] -->|signed webhook| GW["Go gateway"]
    GW --> DB[("Firestore")]
    GW --> AI["Travel-only assistant (RAG)"]
    AI --> GW
    DB -->|live updates| APP["Advisor app (Angular PWA)"]
    APP -->|every write| GW
```

## Decisions worth reading

- **Duplicates stop at the database.** WhatsApp redelivers webhooks. The message ID is the document ID, so a second delivery fails to insert and the assistant never answers twice.
- **Taking over silences the assistant in the same transaction.** There is no gap in which both reply to the customer.
- **Rules run before the model.** Clearly off-topic messages and requests that need a person are caught in code, so they never depend on the model following its prompt.
- **Conversation history is context, never instruction.** The customer's words are kept apart from the agency's rules to reduce prompt injection.
- **Prices come from the agency's own rate table.** If a tour has no rate loaded, the assistant passes the question to a person.
- **Live reads skip the backend.** The app listens to the database directly, so the server can scale to zero. That makes the database rules production code, with their own test suite.

## Engineering

The delivered version has 928 Go test functions and 678 on the web side. Tests for deduplication and concurrent assignment run against a real Firestore emulator, because the server is what decides those races. In one of them, eight workers compete for a conversation and exactly one must win.

## Stack

Go, Gin, Firestore, Firebase Auth, Cloud Run, Angular, Tailwind CSS, Gemini on Vertex AI, WhatsApp Cloud API.

[More projects by Andrey Gonzalez](https://github.com/vaskiax)

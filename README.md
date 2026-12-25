# Thelivu · தெளிவு

**Plain-language legal help for India.** *Thelivu* means "clarity" in Tamil.

![Home page](screenshots/home.png)

## The problem
Rental agreements, legal notices and loan papers are hard to read, and risky clauses are easy to miss.

## What it does
- **Explains documents** clause by clause in English, Tamil or Hindi
- **Flags risky and missing clauses**, with what to ask for instead
- **Answers legal questions** with the Act and section cited
- **Drafts first responses** such as RTI applications and consumer complaints
- **Tracks deadlines** and points to free legal aid when you should see a lawyer
- **Protects privacy** by masking personal identifiers before any AI model sees the text

## Documents it understands
Rental agreements, legal notices, job offers, loan agreements, builder-buyer agreements, health insurance policies and gym or service contracts, plus a general contract check.

## How it works
```mermaid
flowchart LR
    A[Upload or paste] --> B[Mask personal details] --> C[Check clauses] --> D[Explain and cite the law] --> E[Next step: letter, reminder or lawyer]
```

## More you can do
- Compare two versions of an agreement and see what was fixed
- Get fairer wording for a risky or missing clause
- Track what the other side agreed or refused
- Listen to a summary in English, Tamil or Hindi
- Ask by voice, including Tamil and Tanglish words
- Send a polite message to a landlord, HR, lender or insurer

## Grounded answers
Citations that were not found in the law library are removed. In an offline test of the prototype (57 questions):

| Measure | Result |
|---|---|
| In-scope answers citing the right section | 91.5% |
| Made-up citations in final answers | 0 |

This is a small internal test set, not a guarantee of legal accuracy.

## Law covered in the prototype
Tamil Nadu tenancy law, RERA, Code on Wages, RBI lending directions, IRDAI health insurance rules, Consumer Protection Act, RTI Act, Indian Contract Act and more.

## Screenshots
| Risk report | Highlighted clauses |
|---|---|
| ![Report](screenshots/document.png) | ![Clauses](screenshots/clauses-highlight.png) |
| **Cited answers** | **Missing-clause check** |
| ![Ask](screenshots/ask.png) | ![Missing](screenshots/missing-clauses.png) |
| **Letter drafting** | |
| ![Draft](screenshots/draft.png) | |

### Deadlines and reminders
![Deadlines](screenshots/deadlines.png)

### On a phone
<img src="screenshots/mobile.png" width="280" alt="Thelivu on a phone">

## Tech stack
TypeScript, React, Python, FastAPI, LangGraph, Supabase, Clerk, AWS Bedrock

## Status
A working web prototype and mobile app have been built. The production version is in progress.

> Thelivu gives legal information, not legal advice. The demo's law library uses unverified plain-language summaries, so check the official text and consult an advocate.

---
The source code is private. © 2026 Srinivas K M. All rights reserved.

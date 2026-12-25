# Thelivu · தெளிவு

**Plain-language legal help for India.** *Thelivu* means "clarity" in Tamil.

**[Live demo](https://thelivu-h58r.vercel.app)**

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

## Screenshots
| Risk report | Highlighted clauses |
|---|---|
| ![Report](screenshots/document.png) | ![Clauses](screenshots/clauses-highlight.png) |
| **Cited answers** | **Missing-clause check** |
| ![Ask](screenshots/ask.png) | ![Missing](screenshots/missing-clauses.png) |
| **Letter drafting** | |
| ![Draft](screenshots/draft.png) | |

## Tech stack
TypeScript, React, Python, FastAPI, LangGraph, Supabase, Clerk, AWS Bedrock

## Status
A working demo is live. The production build is in progress.

> Thelivu gives legal information, not legal advice. The demo's law library uses unverified plain-language summaries, so check the official text and consult an advocate.

---
The source code is private. © 2026 Srinivas K M. All rights reserved.

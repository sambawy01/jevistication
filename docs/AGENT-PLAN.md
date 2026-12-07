# Loupe as a specialised AI agent — development plan

*Started 2026-12-07 on branch `agent-tier`, at the owner's request. A living plan: skill sets are
logged here as the owner sends them, one domain at a time. No code yet — building waits for "Go".*

## 1. Direction (owner, 2026-12-07)

> "I'm turning Loupe into an AI agent, and I want to make it a super specialized AI agent with an
> exceptional set of skills that can be catering for different domains, experts like engineers,
> doctors, lawyers … Forget about the sovereignty and on-device everything. We're gonna change the
> whole approach."

What this means for the plan:

- **Loupe becomes an expert agent with domain skill sets** — engineering first, then medicine, law and
  other professions.
- **On-device and data sovereignty are no longer requirements.** Cloud models, hosted tools and server
  infrastructure are allowed where they make a skill better.

## 2. What this supersedes

Kept in the repository as history, no longer binding on new work:

| Document | What no longer applies |
|---|---|
| `PRODUCT.md` §4a "Online helper rules" and the on-device promises ("never sends your data to our servers", "we are not in the path") | the on-device-only and fetch-only constraints |
| `STACK.md` | the phone-only model stack, model sizes and memory budgets as hard limits |
| `OCR-ARABIC-PLAN.md`, `HANDOFF-D1-IPHONE.md` | "must run on the device" as the selection rule |

Not superseded unless the owner says otherwise: the never-list's safety rules in `PRODUCT.md` §4 (no
spending, no credentials, human approval for actions) and the agent tier's `ActionGuard`. Whether they
change with the new direction is an open question (section 5).

## 3. How each skill is logged

For every skill, in the owner's words first, then:

| Field | Meaning |
|---|---|
| **Skill** | short name |
| **What it does** | the outcome for the expert using it |
| **Inputs** | what the user gives it (files, drawings, data, questions) |
| **Output** | what comes back (a calculation, a report, a drawing review, code) |
| **Tools / data it needs** | models, calculators, standards, databases, APIs |
| **Limits and checks** | what it must not claim, and how results are verified |
| **Status** | logged · designed · building · done |

## 4. Domains

### 4.1 Engineering

*Awaiting the owner's skill list.*

### 4.2 Medicine

*Later.*

### 4.3 Law

*Later.*

### 4.4 Other domains

*Later.*

## 5. Open questions for the owner (asked one at a time)

- Which engineering disciplines come first (civil, mechanical, electrical, software, …)?
- Who is the user: the professional themselves, or the public asking an expert agent?
- Do the never-list safety rules (no spending, no credentials, approval before acting) carry over?
- Which models and hosting: a hosted frontier model, or a mix with specialised models?

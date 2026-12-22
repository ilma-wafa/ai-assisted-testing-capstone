# AI-Assisted Testing of ParaBank - with human judgement in the loop

**Built to Break. Trained to Fix.** - #BUG_HUNTER

A QA capstone testing a banking web app with an autonomous AI agent (Rova AI) and an API testing tool (Scandium) - then verifying everything the tools claimed before calling any of it a defect.

The point of this project isn't the bug count. It's the judgement: writing prompts that work, telling real defects from false alarms, and backing every claim with evidence. Some of the most useful findings came from *not* trusting the tools.

---

## The one that matters

Rova AI reported a **critical** "valid login rejected" bug. I checked it by hand — a shared-demo reset had wiped the test account, and a freshly registered user logged in fine. **It was a false positive**, and the AI's two "independent" confirmations had both tested the same missing account.

That's the whole project in one finding: an AI testing tool is a starting point, not a verdict.

---

## Results

- **8 Rova AI goal-based missions** across the app's core workflows (login, transfers, bill pay, registration, two end-to-end flows, two exploratory).
- **25 API test cases** in Scandium against a public REST API, plus a separate probe of the bank's own backend.
- **19 confirmed defects** — 3 Critical, 5 High, 4 Medium, 7 Low.
- Every finding classified: **confirmed defect / false positive / expected behaviour / inconclusive**, with reasoning.
- Money-related defects reproduced **up to four independent ways** (AI run, transaction ledger, manual repeat, REST API).
- A daily scheduled regression suite.

---

## The application under test

- **ParaBank** — Parasoft's public online-banking *demo* ([parabank.parasoft.com](https://parabank.parasoft.com)). A practice app, not a real bank. Every account used was created for testing.
- **reqres.in** — a public practice REST API, for the main API suite.

> These are two separate practice applications. They are not integrated, and this project does not treat them as if they were.

---

## Selected findings

| ID | Finding | Severity | How it was confirmed |
|---|---|---|---|
| DEF-16 | REST API reads any account and transfers money **with no authentication** | Critical | API requests sent with no login/session |
| DEF-10 | A logged-in user can view another customer's account by changing an ID in the URL | Critical | UI + API |
| DEF-05 | "Forgot login" shows the password in plain text and logs you straight in | Critical | Reproduced on two customers |
| DEF-01 | A **negative** transfer moves money in reverse | High | AI + ledger + manual + REST API |
| — | Rova's "critical login bug" | **False positive** | A wiped test account, not a defect |

Full list, repro steps and evidence are in the Defect Repository and the evidence index at the end of the Final QA Report.

---

## What's in this repo

| Path | What it is |
|---|---|
| `01_Application_Overview_and_Test_Plan` | Scope, risk-based prioritisation, test data, entry/exit criteria |
| `02_Rova_AI_Testing/` | Rova goal prompts (credentials removed) and execution evidence |
| `03_Scandium_API_Testing/` | API test cases, suites and execution reports |
| `04_Defect_Repository/` | All 19 defects — repro steps, severity, evidence, plus false positives and tool limitations |
| `06_Final_QA_Report` | Findings, frontend-vs-backend comparison, risks, recommendations, evidence index |
| `07_Project_Documentation` | How the project was planned, run and verified |

---

## What this demonstrates

Planning and steering autonomous AI testing with clear, risk-based goals · prompt iteration (one rewrite turned a 185-step run that hung into a clean 12-step one) · reviewing AI output as evidence to verify, not a verdict · API testing with real assertions · investigating how frontend behaviour maps to backend responses · and honesty — the tools' mistakes are recorded next to the bugs they got right.

---

## About

**Ilma Wafa** — QA Engineer. Capstone for the Scandium QA Fellowship 2026.

[LinkedIn](https://www.linkedin.com/in/ilma-wafa) · [GitHub](https://github.com/ilma-wafa)

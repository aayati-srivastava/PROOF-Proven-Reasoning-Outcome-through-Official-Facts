# PROOF
### Proven Reasoning & Outcome through Official Facts

**An AI-powered evidence intelligence system for explainable, evidence-backed eligibility decisions.**

## About the Project

PROOF is an AI-powered eligibility decision system designed to resolve conflicting records and determine whether a student qualifies for a placement opportunity.

Instead of relying on a single document, PROOF analyzes policies, official student records, drafts, and corrections to produce a reliable decision supported by a maximum of five evidence records.

## Problem Statement

Real-world eligibility decisions often involve multiple documents containing outdated information, conflicting records, and official corrections.

Manually identifying the latest authoritative information is time-consuming and can lead to incorrect decisions.

PROOF addresses this challenge through intelligent document analysis, authority resolution, and evidence-based reasoning.

## Key Features

- **Conflict Resolution:** Identifies and resolves conflicting information.
- **Policy Prioritization:** Gives final policies priority over draft policies.
- **Official Corrections:** Recognizes corrections that supersede earlier records.
- **AI-Powered Reasoning:** Analyzes documents to determine eligibility.
- **Evidence Optimization:** Selects up to five relevant evidence records.
- **Explainable Decisions:** Provides decisions supported by document IDs.
- **Counterfactual Testing:** Allows changes in records to be tested against eligibility decisions.

## How It Works

1. Accepts an eligibility question and a collection of documents.
2. Extracts relevant facts from the documents.
3. Resolves conflicts using document authority and corrections.
4. Evaluates the final applicable policy.
5. Produces an eligibility decision.
6. Returns up to five supporting evidence records.

## Technology Stack

- **Frontend:** React, TypeScript, Vite
- **Backend:** Node.js, Express, TypeScript
- **AI / Reasoning:** Groq API
- **Styling:** CSS

## Expected Output

PROOF returns a structured response:

```json
{
  "decision": "eligible",
  "evidence": ["D1", "D3", "D5"]
}
```

Possible decisions:

- `eligible`
- `ineligible`
- `insufficient_info`

The evidence array contains no more than five distinct document IDs.

## Demo Scenario

The demonstration evaluates a student's eligibility for a placement drive using:

- A final placement policy.
- An outdated draft policy.
- An official student CGPA record.
- An earlier backlog record.
- An official correction replacing the earlier backlog record.

The system identifies the authoritative information and generates an evidence-backed decision.

## Project Structure

```text
PROOF/
├── backend-system/
│   └── KLYMB-CONTEXT-WAR-MEMBER-2-COMPLETE/
│       ├── backend/
│       └── reasoning-engine/
├── frontend/
└── README.md
```

## Future Scope

- Support for additional document formats.
- Integration with institutional databases.
- More advanced evidence verification.
- Expanded eligibility policies and use cases.

---

**PROOF — Decisions backed by facts, not assumptions.**

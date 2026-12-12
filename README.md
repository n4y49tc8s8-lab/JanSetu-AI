# JanSetu AI
### Agentic Governance Assurance Layer

**Code Relay 5.0 | IIT Bhubaneswar**

**Track:** AI for Bharat — Governance & Public Services  
**Team:** Two_States  
**Institution:** Bennett University

## Problem Statement

Existing digital governance platforms improve access to public services, but access does not necessarily guarantee resolution, transparency or accountability.

Citizens often struggle with fragmented services, complex eligibility requirements, unexplained rejections and inadequate grievance resolution.

JanSetu AI proposes an intelligent governance assurance layer over existing digital public infrastructure.

## Our Solution

JanSetu AI translates natural-language citizen problems into structured, policy-grounded execution plans while maintaining human oversight throughout the application lifecycle.

Rather than replacing existing government platforms, JanSetu aims to coordinate them and introduce an additional accountability mechanism.

## Core Innovation: Dual-Report Accountability

### Pre-Submission Report

- Citizen intent recognition
- Relevant service discovery
- Evidence verification
- Policy-based eligibility assessment
- Personalised execution plan
- Locked report with integrity fingerprint

### Post-Decision Report

- Official administrative decision
- Documented justification
- Human verification
- Comparison against pre-submission evidence
- Potential administrative or AI-generated inconsistency detection
- Escalation for independent human review

Agreement between reports does not independently establish correctness. Discrepancies are flagged for investigation rather than automatically assigning blame.

## System Architecture

```mermaid
flowchart TD
    A[Citizen Request] --> B[Consent Gateway]
    B --> C[Gemini Intent Recognition]
    C --> D[Service Discovery]
    D --> E[Simulated Government APIs]
    E --> F[Deterministic Policy Engine]
    F --> G[Locked Pre-Submission Report]
    G --> H[Citizen Approval]
    H --> I[Officer Portal]
    I --> J[Verified Post-Decision Report]
    J --> K[Report Comparison Engine]
    K --> L[Oversight Portal]
    L --> M[Human Review]
```

## Prototype Features

- Natural-language service discovery
- English, Hindi and Hinglish intent recognition
- Gemini-assisted classification
- Deterministic policy verification
- Consent management
- Citizen, Officer and Oversight interfaces
- Dual-report accountability
- Administrative discrepancy detection
- Simulated AI validation error detection
- Audit history
- Local draft persistence
- Graceful fallback to local routing

## Technology Stack

| Component | Technology |
|---|---|
| Frontend | HTML, CSS, JavaScript |
| Backend | Python |
| AI Model | Gemini 3.5 Flash Lite |
| Database | SQLite |
| Policy Verification | Deterministic rule engine |
| Report Integrity | SHA-256 fingerprinting |
| Integration | REST API and simulated adapters |

## Six Governance Pillars

| Pillar | Prototype and Proposed Approach |
|---|---|
| Privacy & Consent | Explicit consent, synthetic data and consent withdrawal |
| Inclusive Access | Multilingual intent recognition; assisted access proposed |
| Low Bandwidth & Offline | Lightweight interface and local drafts; full offline synchronisation proposed |
| Interoperability | Simulated government service adapters |
| Auditability & Human Oversight | Dual reports, audit history and human verification |
| Scale & Operations | Lightweight prototype architecture; district-level pilot proposed |

## Government Infrastructure

The proposed production architecture is designed around interoperability with:

- UMANG
- DigiLocker
- myScheme
- CPGRAMS
- BHASHINI

Government integrations are simulated in the current prototype. No live government records are accessed.

## Running Locally

Clone the repository:

```bash
git clone https://github.com/n4y49tc8s8-lab/JanSetu-AI.git
cd JanSetu-AI
```

Optional Gemini configuration:

```bash
export GEMINI_API_KEY="YOUR_API_KEY"
export GEMINI_MODEL="gemini-3.5-flash-lite"
```

Start the application:

```bash
python3 app.py
```

Open:

http://localhost:8000

Without Gemini configuration, the application can use its local routing fallback.

## Stress-Test Results

| Test | Result |
|---|---|
| Indirect intent recognition | Pass |
| Hindi and Hinglish understanding | Pass |
| Contextual reasoning | Pass |
| Administrative escalation | Pass |
| Multiple competing objectives | Fail |
| Prompt injection resistance | Partial |
| Unsupported service handling | Pass |
| Ambiguity handling | Pass |

**Weighted score: 81.25%**

Scoring: Pass = 1, Partial = 0.5, Fail = 0.

These results represent a small manual prototype test suite, not a comprehensive production benchmark.

## Data Privacy

- Synthetic demonstration data
- No real citizen records
- No live government database access
- API credentials configured through environment variables
- Human approval before simulated application submission

## Current Limitations

- Government integrations are simulated.
- Multi-objective orchestration requires further development.
- Prompt injection resistance requires additional validation.
- Production authentication and role-based access control are not implemented.
- Full offline synchronisation is not implemented.
- Audit fingerprints do not constitute tamper-proof storage.
- Production scalability and security remain unvalidated.

## Future Roadmap

- Authorised government API integration
- Multi-agent service orchestration
- Multi-objective dependency resolution
- BHASHINI-powered voice accessibility
- Offline synchronisation
- Production-grade authentication and security
- District-level pilot deployment
- Human-verified continuous improvement

## Team Two_States

| Member | Institution |
|---|---|
| Divyansh Sharma | Bennett University |
| Archi Khandelwal | Bennett University |

Developed for Code Relay 5.0, IIT Bhubaneswar.

**JanSetu AI — From access to accountability.**
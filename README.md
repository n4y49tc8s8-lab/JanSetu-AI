# JanSetu AI — Team Two_States
Code Relay 5.0 | Divyansh Sharma & Archi Khandelwal | Bennett University

## Run locally
Python 3.9+; no dependencies. Run `python3 app.py` and open http://localhost:8000. Optional: `export GEMINI_API_KEY='your-key'` before starting. Gemini 2.5 Flash is the default candidate for low-latency intent classification; availability and live integration are not verified. Without a key, routing is deterministic and labelled accordingly.

## Three-minute demo
1. Citizen: choose Scholarship, discover, keep income 180000 and all evidence valid, grant consent, generate report, approve submission.
2. Officer: choose the case, reject on income, enter justification, record and verify. Oversight: observe discrepancy and record finding.
3. Citizen: repeat with certificate invalid and fault injection enabled; submit, officer rejects on certificate, verify; oversight sees potential AI validation error.
4. Optional: show domicile or grievance routing, missing evidence, stale policy or consent withdrawal. A normal approval yields consistency, not proven correctness.

## Architecture and limitations
Python orchestrates intent routing, synthetic policy lookup, deterministic checks, conditional planning and state transitions. Gemini optionally classifies objectives; this is bounded orchestration, not autonomous multi-agent tool calling or full RAG. Policies and evidence are fictional; government adapters are labels, not actual API integrations. SQLite stores cases and hash-linked audit events; hashes are not tamper-proof. Role switching is simulated, not authentication. No production RBAC, encryption, deletion workflow, complete offline sync, multilingual translation, voice, live submission or independent government authority. Only objective drafts are retained in browser storage. Use fictional data only. Do not expose the server publicly. No API keys committed. The proposed production React/FastAPI stack differs from this dependency-free demo.

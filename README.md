# GenAI-Assisted-HITL-MLOps-Deployment-

# HITL Deployment Review

An experiment in deciding when to trust an AI agent that reviews machine learning model updates before deployment, and when to send the decision to a person.

## The problem
Teams are starting to let AI agents judge whether a model update is safe to release. An agent can be confidently wrong, and its stated confidence is rarely checked against how often it is actually right.

## What it does
1. `dummy_model.py` builds a synthetic dataset that drifts over time, trains a baseline model, and creates 40 candidate updates (needs to be tested on more candidate updates) with automated tests. The true outcome is hidden.
2. `agent.py` sends each update's test results to Claude and records a risk score, a confidence and a suggestion. It is the only file that calls the Claude API, and failures are recorded with their reason.
3. `pipeline.py` corrects the confidence with Platt scaling, applies a gate, and measures false acceptance and false rejection rates.
4. `server.py` serves a local review UI (`approval-queue-ui.html`) where a person approves or sends back each case.
5. `audit.py` keeps an append-only audit log of every event.

**The gate:** an update is auto-cleared only when its calibrated confidence is at least 80% and its risk score is below 70. Everything else goes to a person.

## Run it (Windows PowerShell)
Requires Python 3.10+.

```
pip install numpy pandas anthropic
$env:ANTHROPIC_API_KEY="your-key"
python dummy_model.py
python agent.py 5        # try 5 cases first
python agent.py          # the rest
python pipeline.py
python server.py         # then open http://127.0.0.1:8000
```

## Preliminary results from tested cases (synthetic data, 40 candidates)
- Claude's call matched the true outcome on 90% of cases.
- Calibration error (ECE): 0.163 -> 0.036. Brier score: 0.120 -> 0.094.
- At the 85% gate: 8 auto-cleared, 32 sent to a person. False acceptance 4%, false rejection 59%.

## Limitations
- The data is synthetic and there are only 40 cases, so results are preliminary.
- The threshold sweep is evaluated on the same cases and needs a held-out test.
- The gate only blocks risk of 70 or more, so cases scored 50-69 can still be auto-cleared.
- Not built yet: a GitHub Actions trigger, CrewAI, Evidently, a comparison against a simple rule, and real data.

## About
A final-year student project, built with AI assistance (Claude). [Anzar]

# Partner Onboarding Workflow Automation

Synthetic-data learning project built in December 2026 to practise the skills in the Finmid Entrepreneur in Residence Intern, Ops Focus job description. It uses invented demo records only, not real company or user data.

## What it does
- Mapped onboarding steps, owners and waiting times to find where partners stall before activation.
- Automated reminders, document checks and status updates with audit logs for every transition.
- Measured cycle time by stage and partner type, prioritising fixes with the largest time saving.
- Added guardrails for missing or inconsistent data so automation never approves incomplete cases.

## Architecture
```mermaid
flowchart LR
  A[Synthetic records] --> B[Validation and scoring]
  B --> C[Ranking and flagging]
  C --> D[Report with monitoring guardrails]
  D --> E[Human review before action]
```

## Run
```bash
python3 main.py
python3 test_main.py
```

## Metrics and monitoring
- Mean score and flagged share tracked per run; drift check compares weekly means.
- Guardrail: flagged cases need human review; scores never trigger action alone.
- Limitations: synthetic data, simple weights, no production integration yet.

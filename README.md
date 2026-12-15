# Dinesh Kumar Krishnan

**AI should propose. Humans should approve. Everything should be auditable.**

I build small, testable labs that show what that looks like in SRE and platform operations: agents that are scored before they are trusted, control planes where every write needs an operator's approval, and governance decisions that leave a tamper-evident trail. Each lab runs on synthetic data, ships with unit tests and CI, and documents its own limits.

That point of view comes from running production at scale. I'm an engineering leader in SRE, platform engineering and cloud reliability, with time at Amazon, AWS, Cisco and UST, where the recurring lesson has been that toil goes down when ownership, shared knowledge and automation go up, and that automation only earns trust when it is bounded and observable.

## How the labs fit together

```mermaid
flowchart LR
    subgraph Trust["Can we trust the agent?"]
        EVAL["Agentic SRE<br/>Evaluation Lab"]
    end
    subgraph Control["Can we bound what it does?"]
        MCP["Platform MCP<br/>Control Plane"]
        GOV["Context-Aware<br/>Governance Lab"]
    end
    subgraph Toil["Where is the toil?"]
        KB["SRE Knowledge &<br/>Backlog Engine"]
        OPS["SRE Operations<br/>Analytics"]
        SLO["SLO Control-Loop<br/>Simulator"]
    end
    EVAL --> MCP
    MCP --> KB
    GOV --> MCP
    OPS --> KB
    SLO --> OPS
```

Read left to right: first measure whether an agent's recommendations are safe and evidenced, then give it a control plane that can only act with approval and an audit record, then point it at the backlog and reliability signals where the operational toil actually lives.

## Portfolio

| Lab | What it demonstrates |
| --- | --- |
| [Agentic SRE Evaluation Lab](https://github.com/dineshkkrishnan/agentic-sre-evaluation-lab) | Scores synthetic incident recommendations against separate diagnosis, action-eligibility and evidence rubrics, with a deterministic baseline and an optional local Ollama adapter. No recommended action is ever executed. |
| [Platform MCP Control Plane](https://github.com/dineshkkrishnan/platform-mcp-control-plane) | Working MCP stdio server for a disposable Redis lab: configured roles, dry-run proposals, operator approval outside the agent, stale-state checks and single-use execution with audit events. |
| [Context-Aware Governance Lab](https://github.com/dineshkkrishnan/context-aware-governance-lab) | Rule-based access-policy sandbox that turns synthetic requests into allow / review / deny decisions with reasons and SHA-256 hash-linked audit records. |
| [SRE Knowledge & Backlog Engine](https://github.com/dineshkkrishnan/sre-knowledge-backlog-engine) | Synthetic ops lab linking severity-aware triage, recurring-ticket discovery, knowledge-gap detection and reviewed runbook suggestions, with a local dashboard. |
| [SRE Operations Analytics](https://github.com/dineshkkrishnan/sre-operations-analytics) | Ticket intake, completion, backlog ageing and resolution-time reporting on synthetic data, with automated tests. |
| [SLO Control-Loop Simulator](https://github.com/dineshkkrishnan/sre-operations-analytics/blob/main/docs/slo-simulator.md) | Burn-rate decisions, cooldowns and bounded simulated actions in a synthetic reliability loop. |

All labs use synthetic data only. None contains employer, patient or live-integration data, and none claims measured production impact; each README states its maturity and what has and has not been tested.

## Technical interests

- Site reliability, observability and operational analytics
- Cloud infrastructure, Kubernetes and data platforms
- Release readiness and operational governance
- AI-assisted operations and MCP tooling with human oversight

## Selected publications

- *SLO-Driven Self-Healing Systems for Healthcare IT: Control Loops, Error Budgets, and Observability-Guided Reliability.* Journal of Information Systems Engineering and Management, 2026. [Read](https://jisem-journal.com/index.php/journal/article/view/15256/7385) — the SLO Control-Loop Simulator is the runnable companion to this paper.
- *AI-Enabled Information Governance for Healthcare Productivity Systems: Addressing Limitations of Traditional Data Loss Prevention.* Computer Fraud and Security, 2026. [Read](https://computerfraudsecurity.com/index.php/journal/article/view/1099/792) — the Context-Aware Governance Lab is a rule-based baseline inspired by this work.
- *Patient-Controlled, Consent-Based Health Record Exchange: Structural Preconditions And Overlay Architecture For Population-Scale Implementation* Journal of International Crisis and Risk Communication Research, 2026. [Read](https://jicrcr.com/index.php/jicrcr/article/view/3801/3194)

## Portfolio direction

The labs are independent and still evolving. Near-term work is on the evaluation lab (running real local models against the baseline and publishing the comparison) and the MCP control plane (demo recording and a tagged release). Maturity and limitations are documented in each repository rather than here.

## About

Bengaluru, India. Labs are built with AI pair-programming; all code is reviewed, tested and owned by me.

[LinkedIn](https://www.linkedin.com/in/dinesh-krishnan-11211731/)

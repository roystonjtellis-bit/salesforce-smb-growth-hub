# SMB Growth Hub — Solution Architecture

## Overview

SMB Growth Hub is a Salesforce-based sales productivity prototype that combines a custom Lightning Web Component interface, Agentforce orchestration, Salesforce CRM actions, and a custom Apex opportunity risk engine.

The solution is designed to help sales representatives and managers inspect opportunity health, understand pipeline performance, review activity evidence, and choose practical next actions.

## High-level architecture

```mermaid
flowchart TD
    U[Sales representative or manager] --> SF[Salesforce Sales app]
    SF --> UI[SMB Growth Hub Lightning Web Component]
    SF --> AF[Agentforce Sales Copilot]
    AF --> AR[Agent Router]
    AR --> OI[Opportunity Intelligence]
    AR --> FR[Forecast Risk]
    AR --> NBA[Next Best Action]
    AR --> FAQ[General FAQ]
    AR --> AMB[Ambiguous Question]
    AR --> OFF[Off Topic]
    OI --> CRM[Salesforce CRM actions]
    FR --> CRM
    NBA --> CRM
    OI --> APEX[Opportunity Risk Engine — Apex]
    APEX --> CRM
    CRM --> AF
    AF --> U
```

## Main components

### Salesforce interface

- A custom Lightning Web Component (`smbGrowthBanner`) provides the SMB Growth Hub banner within the Salesforce experience.
- The Agentforce Sales Copilot is embedded in the Salesforce application for conversational access to supported workflows.

### Agentforce orchestration

The Agent Router directs requests to one of six specialist subagents:

- **Opportunity Intelligence** — retrieves and analyzes a specific opportunity, its available fields, and its activity context.
- **Forecast Risk** — supports open-pipeline summaries, stage aggregation, overdue-opportunity identification, and activity review.
- **Next Best Action** — recommends sales actions, prepares customer email drafts for review, and proposes CRM field updates with user confirmation.
- **General FAQ** — handles configured company knowledge questions.
- **Ambiguous Question** — asks for clarification when the request cannot be routed reliably.
- **Off Topic** — redirects requests outside the solution's sales-productivity scope.

The action layer uses Salesforce-provided CRM actions for record retrieval, record details, activity timelines, aggregate queries, email drafting, and record updates. Record updates require user confirmation.

### Apex opportunity risk engine

`OpportunityRiskEngine` is an invocable Apex service. It accepts an Opportunity ID and returns the opportunity name, amount, numerical risk score, risk level, explanation, and recommended action.

The scoring rules are transparent and deterministic. They are business rules, not a machine-learning prediction.

## Risk scoring method

| Signal | Points |
|---|---:|
| Open opportunity with an overdue close date | +35 |
| Missing Next Step | +15 |
| No completed activity date recorded | +20 |
| At least 30 days since the last activity | +15 |
| At least 14 days since the last activity (when below 30 days) | +8 |
| Advanced-stage exposure, when the score is already at least 35 | +10 |

The final score is capped at 100.

| Score | Classification |
|---|---|
| 0–29 | Low |
| 30–59 | Medium |
| 60–100 | High |

The engine checks the opportunity's close date against the runtime date. A missing activity date is treated as a recorded-data signal by this prototype's scoring rules; it should not be interpreted as proof that no customer contact occurred outside Salesforce.

## Demonstrated validation scenarios

The live Salesforce application returned these test outcomes:

| Demonstration scenario | Returned score | Returned classification |
|---|---:|---|
| High-risk opportunity | 80 | High |
| Medium-risk opportunity | 35 | Medium |
| Low-risk opportunity | 0 | Low |

The scenarios demonstrate the numerical score, classification, explanation, and recommended-action outputs. These are demonstration records and should not be interpreted as production customer performance data.

## Data and interpretation safeguards

- Responses should be grounded in records and fields actually returned by Salesforce.
- Missing fields should be identified as unavailable rather than inferred.
- An empty activity query does not establish that no customer engagement occurred; it means no activity records were retrieved.
- Pipeline totals should be reconciled against the underlying opportunity rows and stated query scope.
- Proposed CRM changes require explicit user confirmation.
- Email drafts are presented for review and are not sent automatically.

## Repository and deployment notes

This repository is intended to contain source code, metadata, test code, Agentforce configuration, and implementation documentation. It does not contain Salesforce credentials or authentication tokens.

To run or deploy the project, a developer must connect their own authorized Salesforce org and review the target org, permissions, metadata dependencies, and deployment options before deployment. The Agentforce configuration may require environment-specific setup in the target org.

## Current scope and limitations

- The risk engine is a transparent rules-based prototype, not a statistically validated probability-of-win model.
- Pipeline and activity outputs depend on the fields and records accessible to the running Salesforce user and the configured CRM actions.
- Forecast Category and probability-weighted pipeline analysis require the relevant fields to be retrieved and validated.
- The demonstration data and test scenarios are not evidence of production adoption, business outcomes, or forecast accuracy.

# SMB Growth Hub — AI-Powered Salesforce Sales Copilot

An intelligent sales productivity solution built on the Salesforce Platform, combining Agentforce, Apex and Lightning Web Components to help sales teams improve opportunity visibility, pipeline management and forecast confidence.

## Project Overview

SMB Growth Hub brings together AI-powered sales assistance and transparent, rules-based opportunity risk scoring within Salesforce.

The solution is designed to help sales representatives and managers identify deal risks, understand pipeline performance and take informed next steps.

## Key Capabilities

### 1. Opportunity Intelligence
- Retrieve and analyze Salesforce opportunities.
- Identify missing information and deal risks.
- Review opportunity details and sales activity.
- Provide evidence-based recommendations.

### 2. Opportunity Risk Engine
A custom Apex engine calculates a numerical risk score from 0 to 100.

The scoring framework evaluates:
- Overdue close dates.
- Missing next steps.
- Sales activity inactivity.
- Advanced-stage deal exposure.

Risk classifications:
- **High:** 60–100
- **Medium:** 30–59
- **Low:** 0–29

The engine returns the risk score, classification, explanation and recommended action.

### 3. Forecast Risk Intelligence
- Open pipeline analysis.
- Pipeline aggregation by stage.
- Identification of overdue opportunities.
- Opportunity prioritization.
- Activity timeline review.

### 4. Next Best Action
- Recommended sales actions.
- Customer follow-up email drafting.
- Proposed CRM field updates.
- User confirmation before record changes.

### 5. Agentforce Architecture

The solution uses specialist agents:

- Opportunity Intelligence
- Forecast Risk
- Next Best Action
- General FAQ
- Ambiguous Question
- Off Topic

An Agent Router directs user requests to the appropriate specialist.

## Technology Stack

| Technology | Implementation |
|---|---|
| Salesforce Platform | CRM foundation |
| Agentforce | AI agent orchestration |
| Apex | Opportunity risk engine |
| Lightning Web Components | Custom user interface |
| Salesforce CLI | Development and deployment |
| GitHub | Source control and documentation |

## Demonstration Results

The Apex risk engine was tested against three Salesforce opportunity scenarios:

| Scenario | Risk Score | Classification |
|---|---:|---|
| High-risk opportunity | 80 | High |
| Medium-risk opportunity | 35 | Medium |
| Low-risk opportunity | 0 | Low |

All three scenarios returned the expected classifications in the live Salesforce application.

Additional live demonstrations covered opportunity retrieval, pipeline aggregation, overdue opportunity analysis, activity timeline retrieval and next-best-action recommendations.

## Project Structure

```text
salesforce-smb-growth-hub/
├── force-app/
│   └── main/default/
│       ├── classes/
│       ├── lwc/
│       └── other Salesforce metadata/
├── config/
├── manifest/
├── scripts/
├── package.json
├── sfdx-project.json
└── README.md
```

## Security and Data

This repository contains demonstration source code and configuration. It does not include Salesforce authentication credentials or private org access tokens.

The solution should be configured and tested in the adopting organization's own Salesforce environment. Demonstration records and synthetic activities should not be interpreted as real customer interactions.

## Future Enhancements

- Expanded activity intelligence.
- Improved forecast confidence analysis.
- Additional opportunity prioritization metrics.
- Enhanced executive pipeline dashboards.
- Extended automated sales workflows.

## Author

**Royston Tellis**

Salesforce Solution Engineering | AI & Cloud Solutions | Computer Science & Informatics

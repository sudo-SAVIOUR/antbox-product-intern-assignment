# AntBox Product Intern Assignment
## Reducing the AI Trust Cliff for Customer Support Teams

### 1. Executive Summary

AI can help customer support teams respond faster, but users may lose trust when AI provides incorrect, outdated, or unsupported answers. This creates an adoption challenge: even if AI is useful initially, teams may stop relying on it after repeated mistakes.

This proposal addresses the problem through an **AI Trust Engine** designed for Customer Support Team Leads.

The proposed solution combines two capabilities:

1. **Continuous Context Refresh:** Keeps the AI's knowledge base updated using approved company information, tracks document versions, and flags outdated or conflicting information.
2. **Trust Review Layer:** Shows the evidence behind AI-generated responses, highlights uncertainty, and allows human reviewers to edit, approve, reject, or escalate responses.

The goal is not to promise zero hallucinations. It is to make AI responses more grounded, transparent, reviewable, and trustworthy.

### 2. Target User

**Primary persona:** Customer Support Team Lead

Customer Support Team Leads are responsible for response quality, policy compliance, team productivity, and customer satisfaction.

Their key challenges include:
- AI providing incorrect or outdated policy information.
- Agents spending time checking AI-generated answers.
- Difficulty identifying why an AI response is incorrect.
- Risk of incorrect refunds, escalations, or policy commitments.
- Repeated mistakes that reduce confidence in AI.

### 3. User Research

**Research method:** Structured survey.

**Research instrument:** Customer Support AI Trust & Workflow Survey.

**Survey link:** https://forms.app/customer-support-ai-trust-workflow-survey

**Target:** At least 15 genuine responses.

Research findings, participant details, and direct quotes must be added after collecting and reviewing genuine responses. No findings or participant quotes are claimed in this submission before validation.

The research is intended to understand:
- Where support teams use AI.
- Which AI mistakes reduce trust.
- How frequently agents verify AI responses.
- What level of human control users expect.
- Which context and evidence features would improve confidence.

### 4. Competitive Analysis

The competitive teardown examines Intercom Fin and Zendesk AI Agents through publicly available product documentation.

**Key areas examined:**
- Knowledge grounding.
- Human handoff and escalation.
- AI response testing.
- Knowledge management.
- Performance monitoring.

**Identified product opportunity:**

A support AI experience should not only generate an answer. It should also help the reviewer understand:
- Which source supports the answer.
- Whether the source is current.
- Whether information is missing or conflicting.
- When human approval is needed.
- How verified corrections can improve future responses.

This led to the proposed combination of Continuous Context Refresh and the Trust Review Layer.

### 5. Proposed Product Solution

**Product name:** AntBox AI Trust Engine

#### Module A: Continuous Context Refresh

Purpose: Keep the AI's knowledge base aligned with approved company information.

Core capabilities:
- Connect approved knowledge sources.
- Detect document updates and version changes.
- Identify outdated or expired information.
- Flag conflicting policies.
- Display source dates and versions.
- Maintain a history of knowledge updates.

#### Module B: Trust Review Layer

Purpose: Help support teams evaluate AI responses before sending them.

Core capabilities:
- Display AI-generated draft responses.
- Show supporting knowledge sources.
- Highlight missing information and uncertainty.
- Allow agents to edit, approve, reject, or escalate.
- Require human review for sensitive actions.
- Record verified corrections for future review.

### 6. Example User Journey

A customer asks whether they are eligible for a refund.

1. AI identifies the customer's refund question.
2. The system retrieves the relevant approved refund policy.
3. It checks the policy version and freshness.
4. AI generates a suggested response.
5. The Trust Review Layer displays the response and supporting evidence.
6. If the policy is unclear or conflicting, the system flags the issue.
7. A support agent reviews and edits the response if necessary.
8. The agent approves or escalates it.
9. Verified corrections can be reviewed for future knowledge-base improvements.

### 7. Prototype Overview

The proposed prototype contains six screens:

1. **Dashboard:** Overview of AI-assisted support activity and trust indicators.
2. **Context Health Dashboard:** Shows knowledge freshness, outdated documents, and conflicts.
3. **AI Ticket Review:** Displays the ticket, suggested response, and supporting sources.
4. **Uncertainty Warning:** Highlights missing or conflicting information.
5. **Human Review and Correction:** Allows agents to edit, approve, reject, or escalate.
6. **Correction History:** Displays previously reviewed corrections and their status.

The prototype uses illustrative data to demonstrate the workflow. It does not represent a live integration or measured product performance.

### 8. Success Metrics

**North Star Metric: Verified AI-Assisted Resolution Rate**

$$
\frac{\text{Correctly resolved tickets with AI assistance and human verification}}{\text{Total eligible support tickets}}\times100
$$

This measures the percentage of eligible support tickets that AI helps resolve correctly, with human verification.

**Supporting metrics:**

| Metric | What it measures |
|---|---|
| Unsupported Answer Rate | How often AI gives answers without sufficient evidence |
| Context Freshness | How current the knowledge used by AI is |
| Source Coverage | How often AI responses include supporting sources |
| Human Correction Rate | How often agents need to correct AI responses |
| Human Approval Rate | How often AI suggestions are accepted after review |
| Time to Verify | Time agents spend checking AI responses |
| Week-3 Retention | Whether users continue using AI after three weeks |

### 9. Experiment Plan

**Experiment 1: Continuous Context Refresh**

Compare AI performance with and without updated knowledge sources.

Measure whether outdated-context errors decrease.

**Experiment 2: Trust Review Layer**

Compare the existing response workflow with a workflow that displays sources and uncertainty.

Measure verification time, correction rate, and user confidence.

**Experiment 3: Human Correction Feedback Loop**

Track verified agent corrections and review whether they improve future knowledge retrieval and response quality.

**Experiment 4: Week-3 Retention**

Observe whether teams continue using AI over a four-week period and investigate the reasons behind continued use or abandonment.

### 10. MVP Scope

The first version should focus on:

- A small set of approved knowledge sources.
- Basic document version and freshness tracking.
- Detection of missing or conflicting context.
- Evidence cards for AI responses.
- Uncertainty warnings.
- Human approval and correction controls.
- Correction history.

Automated integrations with multiple platforms and advanced analytics can be considered in later versions.

### 11. Risks and Limitations

- Updating context does not guarantee that hallucinations will disappear.
- Incorrect or conflicting source documents can still lead to incorrect answers.
- Human reviewers can also make mistakes.
- Excessive warnings may slow down support teams.
- Sensitive actions should not be performed automatically without appropriate controls.
- Research conclusions must be validated using genuine participant responses.
- Product performance targets must be tested rather than presented as achieved results.

### 12. Final Recommendation

AntBox should approach AI trust as a continuous product experience rather than a one-time accuracy improvement.

Continuous Context Refresh helps ensure that AI has access to current, approved information. The Trust Review Layer helps people understand, verify, and control the responses generated from that information.

Together, these capabilities can help customer support teams move from simply using AI to confidently relying on it for appropriate tasks.

**Product principle:**

*Don't just make AI answer. Make its answers easier to verify, correct, and trust.*

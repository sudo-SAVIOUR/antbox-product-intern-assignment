# 03 — Product Requirements Document (PRD) & AI Failure Matrix

## 1. Product overview

### Product name
AntBox Trust-first AI Support Copilot

### Problem statement

Customer support teams may stop using AI when its suggestions are incorrect, difficult to verify, or too risky to use without human review.

The product should help support agents use AI efficiently while giving team leads control over important decisions.

**Note:** This is the problem hypothesis. It should be validated using actual user research.

## 2. Target user

### Primary persona: Customer Support Team Lead

**Responsibilities:**
- Monitor support ticket quality.
- Review complicated customer issues.
- Manage escalations.
- Maintain customer support policies.
- Help agents resolve tickets efficiently.

**Pain points to validate:**
- AI-generated replies may contain incorrect information.
- Agents spend time checking AI suggestions.
- Team leads may lack visibility into AI mistakes.
- Important actions require careful human judgement.

## 3. Product goals

1. Make AI-generated answers easier to verify.
2. Reduce unnecessary manual checking.
3. Keep humans in control of consequential actions.
4. Make incorrect AI suggestions easy to correct.
5. Help team leads understand recurring AI failures.

## 4. Non-goals

The first version will not:

- Automatically approve refunds.
- Automatically close sensitive tickets.
- Replace human support agents.
- Make unsupported claims about customer policies.
- Hide uncertainty from users.
- Make irreversible decisions without authorisation.

## 5. Core user journey

1. Agent opens a customer support ticket.
2. AntBox reads the available ticket context and authorised knowledge.
3. AI generates a suggested response.
4. The interface displays the supporting evidence.
5. The agent reviews the suggestion.
6. The agent accepts, edits, or rejects it.
7. If the suggestion involves a sensitive action, a human approval is required.
8. The decision is recorded in the ticket history.

## 6. Functional requirements

### FR-01: AI-generated suggestions

The system must generate a suggested reply based on the available ticket information and approved knowledge sources.

**Acceptance criteria:**
- The suggestion must be clearly labelled as AI-generated.
- The user must be able to edit it.
- The system must not send it without the required user action.

### FR-02: Evidence panel

The system must show the supporting knowledge behind a recommendation.

**Acceptance criteria:**
- Display relevant source titles.
- Allow the user to open the source.
- Identify when no suitable source is available.
- Do not invent citations.

### FR-03: Uncertainty handling

The system must communicate when it lacks sufficient information.

**Acceptance criteria:**
- Missing information must be identified.
- The AI must not present unsupported claims as verified facts.
- The system should recommend human review when necessary.

### FR-04: Human approval

Sensitive decisions must require authorised human approval.

**Acceptance criteria:**
- Refund and escalation recommendations are displayed as suggestions.
- The system identifies the action requiring approval.
- The user can approve or reject the proposed action.
- The system records the approval outcome.

### FR-05: Correction mechanism

Users must be able to report incorrect suggestions.

**Acceptance criteria:**
- Provide a correction or rejection option.
- Allow users to select a reason.
- Preserve the original suggestion for review.
- Record the correction in the decision history.

### FR-06: Audit history

The system must maintain a record of AI-assisted decisions.

**Acceptance criteria:**
- Record the original suggestion.
- Record the user decision.
- Record corrections and approval outcomes.
- Make relevant history accessible to authorised team leads.

## 7. User stories

| ID | User story | Priority |
|---|---|---|
| US-01 | As an agent, I want to see an AI-generated reply so I can respond faster. | P0 |
| US-02 | As an agent, I want to see the source behind an answer so I can verify it. | P0 |
| US-03 | As an agent, I want to edit a reply before sending it. | P0 |
| US-04 | As a team lead, I want sensitive actions to require approval. | P0 |
| US-05 | As an agent, I want to report an incorrect AI suggestion. | P0 |
| US-06 | As a team lead, I want to review AI decision history. | P1 |
| US-07 | As a team lead, I want to identify repeated AI errors. | P1 |

## 8. AI failure matrix

| Failure scenario | Potential impact | Detection | Expected system response |
|---|---|---|---|
| Incorrect policy information | Customer receives misleading information | Compare answer against approved policy source | Flag unsupported answer and request review |
| Outdated knowledge | Incorrect resolution | Check source freshness | Display source date and warn about outdated material |
| Missing ticket context | Incomplete response | Identify missing required fields | Ask agent to provide missing information |
| Hallucinated information | Loss of customer trust | Evidence validation | Do not present unsupported claims as facts |
| Incorrect refund recommendation | Financial or policy risk | Validate against authorised refund rules | Require human approval |
| Incorrect escalation recommendation | Delayed or misrouted support | Review ticket context and escalation rules | Allow agent override |
| Sensitive information exposure | Privacy risk | Apply access and data protection controls | Block unauthorised disclosure |
| Repeated AI failure | Reduced adoption | Monitor correction patterns | Alert authorised team leads to review the issue |

## 9. Trust and safety principles

### Principle 1: Evidence before confidence
AI suggestions should be supported by authorised information.

### Principle 2: Human control
Important customer-impacting decisions remain under human control.

### Principle 3: Honest uncertainty
When the system does not know something, it should say so.

### Principle 4: Easy correction
Users should be able to reject and correct AI suggestions without difficulty.

### Principle 5: Accountability
Important AI-assisted decisions should have an accessible history.

## 10. Success metrics

These are proposed targets for an initial pilot, not measured results.

| Metric | Definition | Initial target |
|---|---|---|
| AI suggestion acceptance rate | Accepted suggestions / reviewed suggestions | Establish baseline, then improve |
| Correction rate | Corrected suggestions / reviewed suggestions | Track and reduce recurring errors |
| Evidence engagement | Suggestions with source inspection / suggestions reviewed | Establish baseline |
| Human approval compliance | Sensitive actions with recorded approval / sensitive actions | 100% |
| Task completion time | Time from ticket opening to resolution | Improve against baseline |
| Week-3 retention | Users active in Week 3 / users active in initial cohort | Improve against baseline |

## 11. MVP scope

### Must have
- AI reply suggestions.
- Evidence panel.
- Edit and reject controls.
- Human approval for sensitive actions.
- Basic decision history.

### Should have
- Correction reasons.
- Uncertainty indicators.
- Team-lead review dashboard.

### Could have
- Advanced trust analytics.
- Team-level AI quality reports.
- Knowledge-gap recommendations.

## 12. Open questions

1. Which support ticket categories create the most AI distrust?
2. Which evidence formats help agents verify answers fastest?
3. What approval process do team leads prefer?
4. How should the system handle conflicting policy sources?
5. Which correction reasons are most useful for improving AI quality?

## 13. Conclusion

AntBox should not compete only on the speed of AI-generated replies.

It should compete on making AI assistance verifiable, controllable, and accountable.

The proposed MVP focuses on three core capabilities:

- Evidence-backed suggestions.
- Human approval for sensitive decisions.
- Easy correction and decision history.

These capabilities create a foundation for AI that support teams can use with greater confidence.

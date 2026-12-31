# 04 — Prototype Specification

## 1. Prototype overview

**Product:** AntBox

**Feature:** AI Trust Engine

**Target user:** Customer Support Team Lead

**Prototype objective:** Demonstrate how AntBox maintains current company knowledge, detects unreliable context, generates evidence-backed AI responses, and allows human approval.

**Prototype type:** Interactive clickable web prototype.

## 2. Core user problem

A support team lead needs to use AI to handle repetitive customer queries but cannot blindly trust its responses.

The prototype should show how the team lead can:
- Check whether AI knowledge is current.
- Identify missing or contradictory information.
- Understand why AI generated an answer.
- Correct an AI recommendation.
- Approve or reject a suggested response.
- Review previous corrections.

## 3. Screen 1 — Dashboard

**Purpose:** Give the team lead an overview of AI reliability and knowledge health.

### UI elements

- AntBox logo and navigation.
- Welcome message.
- AI Trust Overview.
- Context Health status.
- Pending Human Reviews.
- Recent AI Activity.
- Quick access to tickets and knowledge sources.

### Example dashboard content

| Dashboard item | Illustrative value |
|---|---:|
| Connected knowledge sources | 12 |
| Sources up to date | 10 |
| Sources requiring review | 2 |
| Pending AI reviews | 4 |
| Recent corrections | 7 |

**Important:** These are fictional prototype values, not actual company data.

### Interaction

- Click "Review pending" to open the review queue.
- Click "Context Health" to open the context dashboard.
- Click "View tickets" to open the ticket review screen.

## 4. Screen 2 — Context Health Dashboard

**Purpose:** Show whether the AI's knowledge is current and reliable.

### UI elements

- Overall context status.
- Connected knowledge sources.
- Last successful sync.
- Document version.
- Expired document warnings.
- Conflicting document warnings.
- Refresh button.
- Review changes button.

### Example content

| Knowledge source | Version | Status |
|---|---|---|
| Refund Policy | v3.2 | Current |
| Shipping Policy | v2.1 | Current |
| Return Policy | v1.4 | Review needed |
| Discount Policy | v2.0 | Current |

### Interaction

- Click a document to inspect its version.
- Click "Review needed" to view the issue.
- Click "Refresh knowledge" to simulate a refresh.
- Click "Approve update" to simulate manager approval.

**Prototype limitation:** The refresh interaction demonstrates the intended workflow. It does not actually connect to company documents.

## 5. Screen 3 — AI Ticket Review

**Purpose:** Demonstrate the core AI trust experience.

### Example ticket

**Customer:** Alex

**Subject:** Refund request for delayed delivery

**Message:**

"I ordered my product last week and it arrived later than expected. Can I get a refund?"

### AI-generated recommendation

"Thank you for contacting us. I understand your delivery was delayed. I can help check whether your order qualifies for a refund under our current refund policy."

### Evidence panel

| Field | Example |
|---|---|
| Source | Refund Policy |
| Version | v3.2 |
| Status | Current |
| Evidence | Refund eligibility depends on the applicable delivery and refund conditions. |

### Trust indicators

- Evidence available.
- Context current.
- No conflicting source detected.
- Human approval required.

### Interaction

- Click "View source" to inspect the policy.
- Click "Edit response" to modify the AI draft.
- Click "Approve" to simulate approval.
- Click "Reject" to reject the recommendation.

## 6. Screen 4 — Uncertainty Warning

**Purpose:** Demonstrate what happens when AI lacks reliable context.

### Example scenario

A customer asks whether an unusual delivery delay qualifies for compensation.

The available policy documents do not clearly cover the situation.

### Warning displayed

**Insufficient supporting information**

AntBox cannot verify whether this customer qualifies for compensation using the currently approved knowledge sources.

### Available actions

- Request additional customer information.
- Escalate to a team lead.
- Review related policy documents.
- Do not send an unsupported promise.

### Interaction

Click "Escalate to team lead" to open the human review flow.

## 7. Screen 5 — Human Review and Correction

**Purpose:** Allow a team lead to correct AI recommendations.

### UI elements

- Original AI suggestion.
- Supporting evidence.
- Human-edited response.
- Correction reason.
- Approve and reject controls.

### Example

**Original AI suggestion:**

"Your refund has been approved."

**Team lead correction:**

"Your request has been received. Our team will review the order details and confirm whether it qualifies under the refund policy."

**Correction reason:**

AI stated that the refund was approved without evidence of an authorised approval.

### Interaction

- Edit response.
- Select correction reason.
- Approve corrected response.
- Save correction for review.

**Important:** A correction must not automatically become official company policy.

## 8. Screen 6 — Correction History

**Purpose:** Help managers understand recurring AI mistakes.

### UI elements

| Date | Issue | Action |
|---|---|---|
| 30 Dec | Unsupported refund approval | Corrected |
| 29 Dec | Outdated policy retrieved | Source updated |
| 28 Dec | Missing order information | Escalated |

These entries are illustrative prototype content.

### Interaction

- Click an entry to view the original response.
- View the human correction.
- View the source used.
- View whether the correction was approved for knowledge-base improvement.

## 9. Main prototype user flow

1. Team lead opens the dashboard.
2. Team lead checks Context Health.
3. Team lead opens a customer ticket.
4. AI generates a recommendation.
5. AntBox displays supporting evidence and context status.
6. Team lead approves, edits or rejects the recommendation.
7. If evidence is insufficient, the team lead escalates the ticket.
8. The correction is recorded in Correction History.

## 10. Prototype acceptance criteria

| Requirement | Expected result |
|---|---|
| Dashboard navigation | User can open all main sections. |
| Context Health | User can inspect knowledge status. |
| Context refresh | User can simulate an update. |
| AI evidence | User can inspect the source behind a recommendation. |
| Uncertainty handling | User sees a clear warning when evidence is insufficient. |
| Human review | User can edit, approve or reject a suggestion. |
| Correction history | User can inspect previous review decisions. |

## 11. Design direction

**Visual style:** Clean, modern B2B SaaS interface.

**Suggested colours:**
- Dark navy for primary navigation.
- White and light grey for the workspace.
- Green for verified/current information.
- Amber for warnings and review-needed states.
- Red for blocked or critical issues.

**Typography:** Inter or a similar modern sans-serif.

**Design principles:**
- Make evidence easy to find.
- Keep warnings clear and understandable.
- Never make uncertainty look like a successful verification.
- Keep human approval controls visible.
- Avoid overwhelming the team lead with unnecessary information.

## 12. Prototype success criteria

The prototype should help a viewer understand within one minute:

1. What AntBox does.
2. How it maintains updated context.
3. How it identifies unsupported AI answers.
4. Why the human can trust the review process.
5. What happens when AI makes a mistake.

## 13. Important implementation note

The prototype may use simulated ticket data, policy documents and interaction states.

It must clearly distinguish simulated data from real company integrations, real AI outputs and measured product performance.

**Core message: AntBox makes AI recommendations easier to verify, correct and trust.**

---

## Live Clickable Prototype Link

- **Vercel Production Deployment:** https://antbox-ai-trust-engine.vercel.app

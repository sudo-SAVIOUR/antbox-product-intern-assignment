# 02 — Competitive Teardown

## 1. Objective

Evaluate how existing AI customer-support products help teams use AI while maintaining trust, accuracy, and human control.

**Selected persona:** Customer Support Team Leads  
**Products analysed:**
- Intercom Fin
- Zendesk AI and Agent Copilot

**Research method:** Desk research using official product documentation. This is not a hands-on usability test.

---

## 2. Competitor A — Intercom Fin

**Product:** Intercom Fin AI Agent  
**Official resources:**
- [Fin AI Agent explained](https://www.intercom.com/help/en/articles/7120684-fin-ai-agent-explained)
- [What is Fin?](https://www.intercom.com/help/en/articles/9515824-what-is-fin)

### Product overview

Intercom Fin is an AI agent designed to answer customer questions using a company's support knowledge. It can work across channels and escalate conversations to human support teams.

### Key capabilities

| Capability | Description |
|---|---|
| Knowledge-based answers | Uses support articles and other connected knowledge sources. |
| Guidance | Allows teams to configure instructions and policies for responses. |
| Answer inspection | Shows sources and settings that influenced an answer. |
| Human handoff | Can transfer conversations to human agents. |
| Multiple channels | Supports chat, email, voice, and other channels. |
| Testing | Allows teams to test and improve Fin before deployment. |

### Trust-building strengths

- **Source visibility:** Teams can inspect the sources behind generated answers.
- **Policy guidance:** Admins can configure how Fin should respond.
- **Human escalation:** Conversations can be transferred to a human when needed.
- **Pre-deployment testing:** Teams can test answers before customers receive them.

### Potential limitations to investigate

These are product-research questions, not confirmed product defects:
- Can a busy team lead understand why an answer was generated without navigating multiple screens?
- How easy is it to identify outdated or conflicting knowledge?
- Can teams quickly review AI decisions involving sensitive customer requests?
- How clearly are uncertain answers distinguished from well-supported ones?

### Product lesson for AntBox

Make answer evidence visible at the moment a support lead reviews an AI suggestion. Avoid making the user search through settings or documentation to understand the recommendation.

---

## 3. Competitor B — Zendesk AI and Agent Copilot

**Product:** Zendesk AI / Agent Copilot  
**Official resources:**
- [About Agent Copilot](https://support.zendesk.com/hc/en-us/articles/7908817636378-About-agent-copilot)
- [About Zendesk AI agents](https://support.zendesk.com/hc/en-us/articles/6970583409690-About-AI-agents)

### Product overview

Zendesk combines customer-facing AI agents with AI assistance for human support agents.

Agent Copilot helps agents understand tickets, draft responses, classify requests, and identify possible next steps.

### Key capabilities

| Capability | Description |
|---|---|
| Ticket summaries | Summarises customer conversations. |
| Suggested replies | Generates draft responses for agents. |
| Intelligent triage | Classifies tickets using information such as topic and sentiment. |
| Similar tickets | Helps agents find related cases. |
| Suggested assignees | Recommends who should handle a ticket. |
| Agent-approved actions | Allows AI-supported actions with agent approval. |
| AI agents | Can automate customer interactions using authorised systems. |

### Trust-building strengths

- **Human control:** Agents can review AI-generated suggestions.
- **Workflow integration:** AI assistance is embedded in the support workflow.
- **Context support:** Ticket summaries help agents understand customer issues.
- **Approval-based actions:** Some actions can require agent approval.
- **Classification support:** Triage can help organise incoming requests.

### Potential limitations to investigate

These are questions for further testing:
- Can agents easily distinguish AI suggestions from verified ticket facts?
- How much time does reviewing a suggested response actually save?
- Are the reasons behind triage recommendations clear?
- Can team leads identify recurring AI mistakes across tickets?

### Product lesson for AntBox

AI should assist the agent rather than silently take over important decisions. Make review, approval, and correction straightforward.

---

## 4. Side-by-side comparison

| Evaluation area | Intercom Fin | Zendesk AI / Copilot |
|---|---|---|
| Primary focus | Customer-facing AI support | Agent assistance and customer-facing automation |
| Knowledge-based answers | Yes | Yes, through configured knowledge sources |
| Suggested replies | Available through Copilot | Yes |
| Ticket summaries | Support workflow capabilities | Yes |
| Answer/source inspection | Explicit answer inspection capability | Verify exact visibility in the tested workflow |
| Human handoff | Yes | Yes |
| Human-approved actions | Depends on configured workflow | Supported for agent-approved actions |
| Pre-deployment testing | Yes | Testing and configuration options vary by feature |
| Triage | Yes | Yes |

---

## 5. Competitive insights

### Insight 1 — AI needs to show its evidence

An answer can sound convincing without being correct. Showing the source behind an answer gives a support lead a way to check it.

**AntBox opportunity:** Add a visible evidence panel to every AI recommendation.

### Insight 2 — Human control matters for consequential decisions

Refunds, cancellations, and escalations can affect customers and company policy.

**AntBox opportunity:** Require explicit human approval before consequential actions.

### Insight 3 — Trust is also a workflow problem

Even a useful AI suggestion creates extra work if the agent must switch screens, search for context, or manually reconstruct the reasoning.

**AntBox opportunity:** Put the suggestion, supporting evidence, uncertainty, and approval controls together.

### Insight 4 — Correction should be easy

A team needs a simple way to reject an incorrect suggestion and explain what was wrong.

**AntBox opportunity:** Add correction reasons and a review history so teams can identify recurring failure patterns.

---

## 6. AntBox product opportunity

**Proposed concept:** Trust-first AI Support Copilot

A support-team workspace that helps agents draft replies and recommend next steps while keeping team leads in control.

### Proposed features

| Feature | User benefit |
|---|---|
| Evidence-backed suggestions | Makes answers easier to verify |
| Confidence and uncertainty indicators | Helps users recognise when to review carefully |
| Human approval for sensitive actions | Prevents unapproved consequential actions |
| One-click correction | Makes it easier to report mistakes |
| Decision history | Helps team leads audit AI-assisted work |
| Escalation recommendations | Helps route complex cases to people |

---

## 7. Prioritisation

| Priority | Feature | Reason |
|---|---|---|
| P0 | Evidence-backed suggestions | Core trust requirement |
| P0 | Human approval for sensitive actions | Keeps consequential decisions under human control |
| P0 | Easy correction and override | Gives users control when AI is wrong |
| P1 | Decision history | Supports team review and accountability |
| P1 | Uncertainty indicators | Helps users decide when to verify |
| P2 | Team-level trust analytics | Helps identify patterns over time |

---

## 8. Competitive gap and differentiation

The opportunity is not simply to build another AI reply generator.

AntBox can differentiate through a focused review experience that makes four things immediately clear:
- What is the AI recommending?
- What evidence supports the recommendation?
- What could be uncertain or incorrect?
- What does the human need to approve?

This creates a clear product direction: AI that earns trust through evidence, control, and accountability.

---

## 9. Sources

- Intercom, Fin AI Agent explained: https://www.intercom.com/help/en/articles/7120684-fin-ai-agent-explained
- Intercom, What is Fin?: https://www.intercom.com/help/en/articles/9515824-what-is-fin
- Zendesk, About Agent Copilot: https://support.zendesk.com/hc/en-us/articles/7908817636378-About-agent-copilot
- Zendesk, About AI agents: https://support.zendesk.com/hc/en-us/articles/6970583409690-About-AI-agents

*Research note: Competitor capabilities are based on official documentation available on 31 December 2026. Feature availability may depend on plan, configuration, and product version. No direct hands-on testing is claimed.*

# 03 — AI Failure Matrix

Extracted from Section 8 & Section 9 of [PRD.md](./PRD.md) for quick review.

## AI Failure Matrix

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

## Trust and Safety Principles

1. **Evidence before confidence:** AI suggestions should be supported by authorised information.
2. **Human control:** Important customer-impacting decisions remain under human control.
3. **Honest uncertainty:** When the system does not know something, it should say so.
4. **Easy correction:** Users should be able to reject and correct AI suggestions without difficulty.
5. **Accountability:** Important AI-assisted decisions should have an accessible history.

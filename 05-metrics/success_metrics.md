# 05 — Metrics & Experiment Plan

## 1. Objective

Measure whether AntBox's AI Trust Engine helps customer support teams:

- Reduce incorrect AI-generated responses.
- Reduce outdated-context errors.
- Increase confidence in AI recommendations.
- Reduce unnecessary manual verification.
- Maintain AI usage beyond the initial weeks.

The main problem being investigated is the AI Trust Cliff: users may stop relying on AI when repeated mistakes make it difficult to trust.

**Important:** The figures in this document are proposed targets, not measured results.

## 2. North Star Metric

### Verified AI-Assisted Resolution Rate

**Definition:**

Percentage of eligible support tickets where an AI-assisted response is reviewed, approved or appropriately corrected by a human and successfully used to resolve the ticket.

$$
\text{Rate} =
\frac{\text{Verified AI-assisted resolutions}}
{\text{Eligible support tickets}}
\times 100
$$

**Why this metric?**

It measures useful AI assistance rather than simply counting generated responses.

A high number of AI-generated answers does not necessarily mean the AI is reliable or helpful.

## 3. Key product metrics

| Metric | Definition | Purpose |
|---|---|---|
| Unsupported Answer Rate | Reviewed answers containing unsupported claims / reviewed answers | Measure hallucination-related problems. |
| Context Freshness Rate | Relevant sources within validity period / relevant sources | Measure knowledge freshness. |
| Source Coverage | Answers with traceable supporting sources / answers requiring evidence | Measure traceability. |
| Human Correction Rate | Suggestions requiring substantive correction / reviewed suggestions | Measure AI recommendation quality. |
| Human Approval Rate | Suggestions approved without substantive changes / reviewed suggestions | Measure usefulness. |
| Time to Verify | Average time required to review an AI suggestion | Measure review efficiency. |
| Context Sync Success Rate | Successful knowledge updates / attempted updates | Measure context reliability. |
| Week-3 Retention | Users active in Week 3 / users who started using the product | Measure continued adoption. |

## 4. Retention measurement

The original problem is that users stop relying on AI by Week 3.

AntBox should track activity over time.

| Period | What to measure |
|---|---|
| Week 1 | Initial adoption and first successful AI-assisted tasks |
| Week 2 | Repeat usage and correction behaviour |
| Week 3 | Continued usage, trust and verified resolutions |
| Week 4 | Longer-term adoption and workflow integration |

**Proposed experiment target:** Improve Week-3 active usage compared with the existing workflow baseline.

The actual target should be established after baseline measurement.

## 5. Experiment A — Continuous Context Refresh

**Hypothesis:**

If AI retrieves current, approved company information, context-related incorrect answers will decrease.

### Experiment design

- Use a controlled set of support questions.
- Prepare approved policy documents with known versions.
- Introduce a policy update.
- Compare responses generated using the previous context with responses using the updated context.
- Review whether the answer cites the correct version.

### Success criteria

- Updated policies are reflected in retrieval.
- Outdated policies are identified.
- Contradictory documents trigger warnings.
- Unsupported answers do not silently become definitive responses.

### Measurements

- Context Freshness Rate.
- Unsupported Answer Rate.
- Context Sync Success Rate.
- Correct source retrieval rate.

## 6. Experiment B — Trust Review Layer

**Hypothesis:**

If support leads can see supporting evidence and uncertainty, they can review AI recommendations more efficiently.

### Experiment design

Compare two workflows:

**Workflow A:** Existing AI response without a dedicated evidence review interface.

**Workflow B:** AntBox response with supporting sources, context status, uncertainty indicators and human approval controls.

Ask participants to review comparable support scenarios.

### Measurements

- Time to Verify.
- Human Correction Rate.
- Unsupported claims identified.
- Reviewer understanding of the supporting evidence.
- Reviewer confidence in the decision.

### Success criteria

AntBox should help participants identify unsupported answers and understand why the AI made a recommendation without increasing review burden unnecessarily.

## 7. Experiment C — Human Correction Feedback Loop

**Hypothesis:**

If verified human corrections are incorporated into the approved knowledge workflow, repeated errors may decrease.

### Experiment design

1. Generate an AI recommendation.
2. Have a human reviewer identify an error.
3. Record the correction and its reason.
4. Have an authorised manager review whether it reflects a reusable knowledge update.
5. Update the approved knowledge source if appropriate.
6. Test similar questions again.

### Measurements

- Repeated error rate.
- Correction approval rate.
- Knowledge update accuracy.
- Time taken to resolve recurring issues.

**Important:** A single corrected response should not automatically be treated as a company-wide policy update.

## 8. Experiment D — User retention

**Hypothesis:**

If AntBox makes AI more reliable and easier to verify, customer support users will continue using it beyond Week 3.

### Experiment design

- Recruit a small group of support professionals.
- Record their initial AI usage.
- Provide access to the prototype or MVP.
- Collect usage data over multiple weeks where feasible.
- Ask participants about trust and workflow friction at regular intervals.

### Measurements

- Weekly active users.
- Repeat usage.
- Week-3 retention.
- Verified AI-assisted resolutions.
- Reported trust and perceived usefulness.

## 9. Proposed initial targets

These are hypotheses for an initial product experiment, not industry benchmarks.

| Metric | Initial target |
|---|---|
| Context sync success | 95% or higher |
| Source coverage | 90% or higher |
| Outdated context detected in test cases | 95% or higher |
| Unsupported answer rate | Lower than baseline |
| Time to verify | Lower than baseline |
| Week-3 retention | Higher than baseline |

Targets should be revised after collecting baseline data and testing with real users.

## 10. Qualitative feedback questions

Ask support professionals:

1. What makes you hesitate before using an AI-generated response?
2. How do you currently verify whether AI information is correct?
3. Have you encountered outdated or contradictory company information?
4. Would seeing the source and version of a policy make reviewing AI easier?
5. What should AI do when it cannot find sufficient evidence?
6. Which actions should always require human approval?
7. Would a context-refresh system make you more comfortable using AI regularly? Why?

## 11. Risks and measurement limitations

| Risk | Mitigation |
|---|---|
| AI appears accurate but uses the wrong source | Review evidence relevance, not just answer wording. |
| Context is updated incorrectly | Require source validation and authorised approval. |
| Human approval is treated as proof of correctness | Independently audit a sample of approved responses. |
| More AI usage is mistaken for more trust | Measure successful outcomes and user feedback alongside usage. |
| Small participant sample creates misleading results | Report sample size and limitations clearly. |
| Week-3 retention is affected by other factors | Compare similar user groups and document confounding factors. |

## 12. Expected learning outcomes

After the experiments, AntBox should understand:

- Whether context refresh reduces errors caused by outdated knowledge.
- Whether source visibility makes AI easier to verify.
- Whether uncertainty indicators help prevent unsupported recommendations.
- Whether verified human corrections reduce repeated mistakes.
- Whether improved trust translates into repeat AI usage.

## 13. Conclusion

AntBox should not measure success only by how many responses AI generates.

It should measure whether those responses are supported by current knowledge, correctly reviewed and useful in real customer-support workflows.

**Core measurement principle: Measure reliability and verified usefulness, not just automation volume.**

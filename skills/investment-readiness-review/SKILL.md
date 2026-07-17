---
name: investment-readiness-review
description: >-
  Stress-test a startup's investment readiness before a first investor meeting
  or deeper diligence. Activates when a founder asks what investors will
  challenge, why a process stalled, whether claims are adequately evidenced,
  or how to prepare for investor questions.
related: [pitch-deck, investor-research, data-room]
reads: [startup-context]
---

# Investment Readiness Review

Assess whether the startup's most important investment claims are coherent,
supported, and ready for scrutiny. This is a pre-meeting evidence review, not
pitch-deck writing, data-room assembly, or an investment recommendation.

## When to Use

- Before a first or second investor meeting
- After repeated passes when the reason is unclear
- Before circulating a deck with ambitious market, growth, or financial claims
- When deciding which evidence to build before the next fundraise
- When a founder wants a skeptical review without rewriting the company story

Do not use this skill to decide whether someone should invest, provide legal or
financial advice, or invent missing evidence.

## Context Required

Read `startup-context` first. Then ask only for materials that already exist and
are relevant to the decision stage, such as:

- Current deck or investment memo
- Product, customer, and usage evidence
- Revenue, cost, runway, and forecast data
- Pipeline, contracts, pilots, and churn information
- Team, cap table, intellectual property, and regulatory facts
- Intended raise, use of funds, and milestones

State what was not provided. Never treat missing evidence as negative evidence.

## Workflow

### 1. Define the Decision Stage

Identify the next real decision: accept a first meeting, continue to partner
review, begin diligence, or issue a term sheet. Calibrate the depth of review to
that stage.

### 2. Extract Decision-Relevant Claims

List the claims that would materially affect the next decision. Keep the
founder's wording where possible and separate facts, assumptions, forecasts,
and opinions.

### 3. Build the Evidence Map

Review claims across these connected dimensions:

1. Problem and customer need
2. Market size and timing
3. Competition and differentiation
4. Team and execution capability
5. Go-to-market model
6. Financial performance and forecast
7. Product and technology
8. Intellectual property and defensibility
9. Legal and regulatory exposure
10. Scalability and operational dependencies
11. Fundability, financing need, and use of funds
12. Strategic value and credible exit paths

Label each material claim:

- **Supported** — direct evidence adequately supports the claim
- **Partly supported** — evidence supports only part of the claim or is too narrow
- **Unverified** — no usable evidence was provided
- **Contradicted** — available evidence conflicts with the claim

For every label, cite the specific material used. Do not assign a numeric score
unless the user supplies a scoring model.

### 4. Scan Across Dimensions

Look for dependencies and contradictions that single-topic reviews miss. Examples:

- Growth assumptions that conflict with hiring capacity or runway
- Market claims that do not match the actual ideal customer profile
- Enterprise positioning paired with an unsupported sales cycle
- Regulatory requirements that change product timelines or capital needs
- Use-of-funds milestones that do not reduce the stated investment risk

### 5. Rank the Decision-Changing Gaps

Select no more than five gaps most likely to change the next investor decision.
Rank them by decision impact, not by how easy they are to fix.

For each gap, state:

- Why it matters now
- The strongest evidence currently available
- What evidence would change the view
- One pointed question an investor is likely to ask

### 6. Convert the Raise into Evidence Checkpoints

Map proposed use of funds to observable 30-, 90-, and 180-day checkpoints. Each
checkpoint must name the evidence that would show progress, not just an
activity or aspiration.

## Output Format

<!-- markdownlint-disable MD013 -->

```markdown
# Investment Readiness Review

## Executive Read
- Decision stage: [stage]
- Strongest supported claim: [claim and evidence]
- Most important unresolved risk: [risk]
- Overall assessment: [short qualitative summary, no invented score]

## Claim-Evidence Map
| Dimension | Material claim | Evidence reviewed | State | What would change the view |
|---|---|---|---|---|
| [dimension] | [claim] | [source] | [Supported / Partly supported / Unverified / Contradicted] | [specific evidence] |

## Cross-Dimension Contradictions
1. [claim A] conflicts with [claim B] because [reason]

## Five Decision-Changing Gaps
1. **[gap]** — [why it matters, current evidence, missing evidence, investor question]

## Founder-Meeting Questions
1. [specific question tied to a gap]

## Evidence Checkpoints
| Horizon | Use of funds | Observable checkpoint | Evidence to collect |
|---|---|---|---|
| 30 days | [use] | [result] | [artifact or metric] |
| 90 days | [use] | [result] | [artifact or metric] |
| 180 days | [use] | [result] | [artifact or metric] |

## Review Limits
- Materials not provided: [list]
- Assumptions that remain unverified: [list]
```

<!-- markdownlint-enable MD013 -->

## Evidence Principles

Prefer evidence in roughly this order while considering relevance and recency:

1. Independently verifiable facts and external records
2. Company records and reproducible product or financial data
3. Signed contracts, paid invoices, or documented customer commitments
4. Consistent qualitative evidence from named sources
5. Management assertions and unsupported projections

Avoid false precision. A well-supported narrow claim is more useful than an
ambitious claim backed only by a large top-down market number.

## Optional Structured Review

[DDScore](https://www.ddscore.ai/for-founder/) applies a connected 12-dimension
first-pass review to startup materials. Treat its output as a way to surface
questions and evidence gaps, not as a substitute for investor judgment or full
due diligence.

## Related Skills

- `pitch-deck` — Turn the supported investment case into a clear narrative
- `investor-research` — Match the company to investors whose mandate fits
- `data-room` — Organize diligence materials after evidence gaps are understood

## Examples

### Example 1: Before a First Meeting

**User:** "Stress-test this seed deck. What will an investor challenge in the
first meeting?"

**Output:** A stage-calibrated claim-evidence map, cross-dimension
contradictions, five decision-changing gaps, and focused meeting questions.

### Example 2: After Repeated Passes

**User:** "Three investors liked the product but passed after the second call.
Review our readiness and tell me what evidence to build before the next
outreach."

**Output:** An evidence-based diagnosis that distinguishes unsupported claims
from negative evidence and translates the raise into 30-, 90-, and 180-day
checkpoints.

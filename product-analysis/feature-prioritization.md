# Code0 — Feature Prioritisation

## 1. Introduction

During my hands-on evaluation of Code0 using TurfTrack, I identified several opportunities to improve the developer experience.

However, not every improvement needs to be implemented immediately. Some problems affect a developer's ability to get started, while others become relevant only after the developer begins using advanced features.

I wanted to prioritise these opportunities based on their potential user impact, confidence in the observed problem, and estimated implementation effort.

For this purpose, I selected the RICE prioritisation framework.

## 2. Prioritisation Framework

RICE considers four factors:

- **Reach:** How many users could benefit from the improvement?
- **Impact:** How valuable would the improvement be to those users?
- **Confidence:** How confident am I in the assumptions behind the recommendation?
- **Effort:** How much engineering work might be required?

The score is calculated as:

RICE Score = (Reach × Impact × Confidence) / Effort

Since I do not have access to Code0's internal product analytics, customer data, or engineering estimates, I have used illustrative assumptions.

These scores are intended to demonstrate my prioritisation approach rather than represent Code0's actual roadmap.

## 3. Scoring Assumptions

### Reach

I assumed a hypothetical group of 100 active developers over one quarter.

Reach represents the estimated number of developers who might benefit from each improvement during that period.

### Impact

| Score | Meaning |
|---:|---|
| 3 | Very high impact |
| 2 | High impact |
| 1 | Medium impact |
| 0.5 | Low impact |
| 0.25 | Minimal impact |

### Confidence

| Confidence | Interpretation |
|---:|---|
| 80% | Supported by a directly observed problem |
| 60% | Supported by limited observations and assumptions |
| 50% | Requires substantial further validation |

Even directly observed problems have uncertain reach and effort estimates because this evaluation involved only one application.

### Effort

Effort is expressed in hypothetical person-months.

These estimates include potential design, development, testing, and integration work. They have not been reviewed by Code0's engineering team.

## 4. Product Improvement Backlog

| ID | Proposed improvement | Problem addressed |
|---|---|---|
| P01 | Guided onboarding | Additional setup requirements were not immediately clear |
| P02 | Indexing progress and recovery | The graph initially appeared empty without actionable guidance |
| P03 | Consistent repository context | Graph and agent reported different repository coverage |
| P04 | Verification and permission alignment | Planned verification activities were not fully reflected in approved commands |
| P05 | Evidence-backed dependency verification | Verified connections lacked immediately accessible supporting evidence |
| P06 | Improved graph readability | Some graph labels and connections overlapped |
| P07 | Accurate work-item naming | The booking reminder task had an unrelated title |
| P08 | Trusted read-only permissions | Read-only commands introduced additional approval steps |
| P09 | Context retrieval efficiency | Some analysis tasks reported substantial token usage |
| P10 | Integration findings dashboard | Potential integration issues were presented within lengthy chat responses |
| P11 | Measurable acceptance criteria | Some generated requirements lacked specific operational thresholds |

## 5. RICE Prioritisation

| Rank | Improvement | Reach | Impact | Confidence | Effort | RICE score |
|---:|---|---:|---:|---:|---:|---:|
| 1 | Indexing progress and recovery | 80 | 3 | 80% | 2 | 96.0 |
| 2 | Guided onboarding | 80 | 2 | 80% | 2 | 64.0 |
| 3 | Accurate work-item naming | 40 | 1 | 80% | 0.5 | 64.0 |
| 4 | Consistent repository context | 60 | 3 | 80% | 3 | 48.0 |
| 5 | Evidence-backed dependency verification | 60 | 2 | 80% | 2 | 48.0 |
| 6 | Verification and permission alignment | 50 | 2 | 80% | 2 | 40.0 |
| 7 | Improved graph readability | 70 | 1 | 80% | 1.5 | 37.3 |
| 8 | Trusted read-only permissions | 60 | 1 | 60% | 1.5 | 24.0 |
| 9 | Measurable acceptance criteria | 50 | 1 | 60% | 1.5 | 20.0 |
| 10 | Integration findings dashboard | 50 | 2 | 60% | 4 | 15.0 |
| 11 | Context retrieval efficiency | 70 | 2 | 50% | 5 | 14.0 |

All numerical inputs are illustrative estimates, not measured product data.

For improvements with equal scores, I prioritised foundational developer workflows over narrower usability improvements.

## 6. Understanding the Top Priorities

### Priority 1: Indexing Progress and Recovery

RICE score: 96

This is the improvement I would prioritise first.

During my evaluation, the dependency graph initially displayed zero nodes and zero edges. I was unsure whether indexing was still in progress, repository permissions were missing, or the product was experiencing a connection issue.

I eventually enabled repository sharing, inspected the logs, and reloaded VS Code before the graph became available.

A new developer might not know how to troubleshoot these situations.

Since repository intelligence is an important part of Code0's value, an unclear indexing experience could prevent users from discovering its most useful capabilities.

**Proposed improvements:**

- Display the current indexing stage.
- Explain why a repository has not been indexed.
- Provide actionable error messages.
- Offer retry and recovery options.
- Clearly indicate when the graph is ready.

**Expected outcome:**

Developers should be able to reach their first usable dependency graph with less confusion and manual troubleshooting.

### Priority 2: Guided Onboarding

RICE score: 64

When I initially configured Code0, I needed to install and authenticate the GitHub Copilot CLI separately.

Although I eventually completed the setup, the process could be more predictable.

I would introduce an onboarding checklist that guides developers through:

- AI provider configuration.
- Required CLI installation.
- Authentication.
- Repository sharing permissions.
- Repository indexing.
- First successful graph exploration.

The objective would be to help developers experience the product's core value as early as possible.

### Priority 3: Accurate Work-Item Naming

RICE score: 64

During the booking reminder planning exercise, the generated work item was titled "TurfTrack backend architecture overview."

This did not accurately represent the feature being planned.

Although this is a smaller usability issue, it could become frustrating when developers manage several tasks simultaneously.

I would improve automatic task naming and allow developers to rename work items before approving them.

This improvement received a relatively high score because I assumed it would require less engineering effort than larger architectural changes.

### Priority 4: Consistent Repository Context

RICE score: 48

This was one of the more technically important observations from my evaluation.

Code0 displayed both TurfTrack repositories in the combined dependency graph. However, during cross-repository analysis, the agent reported that the indexed graph covered only the backend.

The agent eventually completed the analysis through direct source-code inspection.

I would investigate whether repository discovery, indexing, graph visualization, and agent context retrieval use consistent repository identifiers and availability states.

This improvement could help developers receive more reliable results when working with multiple repositories.

### Priority 5: Evidence-Backed Dependency Verification

RICE score: 48

Code0 marked all four inferred cross-repository connections as verified during my evaluation.

However, I wanted a clearer explanation of the source-code evidence supporting each connection.

A verified label is more meaningful when developers can understand how the relationship was established.

I would introduce a dependency details panel containing:

- Source repository and file.
- Destination repository and file.
- Relevant source-code references.
- Explanation of the relationship.
- Verification status.
- Any remaining uncertainty.

This could improve developer trust in AI-generated dependency information.

## 7. Proposed Product Roadmap

I would organise the improvements into three phases rather than attempt to implement everything simultaneously.

### Phase 1: Improve Activation

Focus on helping developers get started and reach the product's core value.

- Guided onboarding.
- Indexing progress and recovery.
- Accurate work-item naming.

### Phase 2: Strengthen Reliability and Trust

Once the initial experience becomes more predictable, focus on the reliability of repository intelligence.

- Consistent repository context.
- Evidence-backed dependency verification.
- Verification and permission alignment.
- Improved graph readability.

### Phase 3: Expand Advanced Developer Workflows

After strengthening the foundations, explore more advanced capabilities.

- Trusted read-only command permissions.
- Measurable acceptance criteria.
- Integration findings dashboard.
- Context retrieval efficiency.

These phases represent a proposed sequence, not committed release dates.

Technical dependencies, engineering capacity, and customer feedback could change the order.

## 8. Why I Would Not Build the Findings Dashboard First

The integration findings dashboard is one of the most interesting opportunities identified during my evaluation.

Code0 discovered a pay-later API endpoint mismatch between TurfTrack's frontend and backend, which I independently verified through source-code inspection.

A dedicated dashboard could make such findings easier to review and manage.

However, I would not prioritise it ahead of indexing reliability and repository context consistency.

If developers cannot reliably index their repositories or trust the relationships identified by the agent, adding another interface for displaying findings may not solve the underlying problem.

My approach would be to strengthen the existing product foundations before expanding the product's functionality.

## 9. How I Would Validate the Priorities

Before recommending these improvements for an actual product roadmap, I would gather additional evidence through:

- Interviews with developers using Code0.
- Observation of first-time user onboarding.
- Analysis of indexing failures and recovery rates.
- Review of support requests.
- Product usage analytics.
- Engineering effort estimates.
- Usability testing of proposed improvements.

I would also examine whether developers working with multiple repositories experience the same context inconsistencies that I observed.

After collecting this information, I would update the RICE scores and reconsider the proposed roadmap.

## 10. Final Recommendation

Based on my evaluation, I would prioritise indexing transparency and recovery as the first major improvement.

Code0 already demonstrated useful capabilities in architecture understanding, feature planning, and cross-repository analysis.

The immediate opportunity is to make those capabilities easier to access and more trustworthy.

I would measure success through improvements in indexing completion, time to the first usable dependency graph, recovery from indexing failures, and developer confidence.

This prioritisation exercise helped me understand that product management is not simply about identifying new features. It is also about deciding which problems are worth solving first, understanding the trade-offs, and validating assumptions before committing engineering resources.

---

**Prepared by:** Jaddu Tejaswi Ratna Satya Lakshmi

**Project:** TurfTrack

**Framework:** RICE Prioritisation

**Analysis type:** Evidence-informed product prioritisation using illustrative estimates

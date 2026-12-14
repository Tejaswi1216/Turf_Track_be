# Code0 — Success Metrics and KPIs

## 1. Introduction

After preparing the product requirements document for repository indexing and recovery, I wanted to define how I would measure the success of the proposed improvement.

Introducing a new interface or adding a retry button does not automatically mean the developer experience has improved.

The real outcome should be that developers can access repository intelligence more easily, understand what is happening, and recover from failures without unnecessary troubleshooting.

## 2. Primary Success Metric

### First Usable Graph Activation Rate

I would select the first usable graph activation rate as the primary success metric for this feature.

This measures the percentage of new developers who successfully access their first usable repository graph within 15 minutes of beginning repository setup.

**Formula:**

Activation Rate = (New users accessing their first usable graph within 15 minutes / Total new users beginning repository setup) × 100

I selected this metric because it connects the proposed improvement directly to the developer's ability to experience Code0's core repository intelligence capabilities.

A successful indexing operation alone does not necessarily mean that the developer has accessed or understood the graph.

The 15-minute window is an initial measurement assumption that should be validated using actual onboarding data.

## 3. Key Performance Indicators

| KPI | Measurement | Proposed target |
|---|---|---|
| First usable graph activation rate | Percentage of new users accessing their first usable graph within 15 minutes | 20% relative increase |
| Indexing completion rate | Percentage of started indexing attempts completed successfully | 95% or higher |
| Time to first usable graph | Median time between repository setup and first usable graph access | 30% reduction |
| Indexing recovery rate | Percentage of recoverable failure episodes resolved within 15 minutes | 80% or higher |
| Onboarding completion rate | Percentage of new users completing required setup steps within 24 hours | 15% relative increase |
| Indexing-related support request rate | Number of indexing-related support requests per 100 active developers | 25% reduction |
| Developer confidence | Average rating of how clearly users understand their repository status | 4 out of 5 |

These targets are proposed for discussion. They are not actual Code0 performance results or validated business commitments.

## 4. Metric Definitions

### 4.1 Indexing Completion Rate

Indexing Completion Rate = (Successful indexing attempts / Total started indexing attempts) × 100

This metric helps identify whether repositories are being indexed successfully.

Each indexing attempt should have a unique identifier. Attempts that are still running should be reported separately until they reach a terminal state or an agreed timeout.

### 4.2 Time to First Usable Graph

Time to First Usable Graph = First usable graph access time − Repository setup start time

I would measure both the median and the 90th percentile.

The median represents the typical successful experience, while the 90th percentile helps identify developers experiencing longer delays.

Users who never reach a usable graph should be reported separately through the activation rate.

### 4.3 Indexing Recovery Rate

Recovery Rate = (Recoverable failure episodes resolved within 15 minutes / Total recoverable failure episodes) × 100

Multiple retries associated with the same failure should be grouped into one recovery episode.

This would help determine whether the proposed recovery experience actually helps developers continue their work.

### 4.4 Onboarding Completion Rate

Onboarding Completion Rate = (New users completing required setup within 24 hours / New users starting setup) × 100

This metric would help identify whether clearer guidance reduces abandonment during initial configuration.

### 4.5 Developer Confidence

After a developer completes indexing or recovers from a failure, I would ask a short feedback question:

"How clearly did Code0 explain the current status of your repository?"

Users could respond on a scale of 1 to 5.

I would also track the survey response rate to understand whether the collected feedback represents a meaningful portion of users.

## 5. Developer Activation Funnel

I would track the following stages of the developer journey:

1. Repository setup started.
2. Repository detected.
3. Required permissions granted.
4. Indexing started.
5. Indexing completed.
6. Usable dependency graph accessed.

The purpose of this funnel is to understand where developers encounter difficulties or abandon the process.

For example, if many users stop after repository detection, the permission or configuration experience may need improvement.

If indexing starts successfully but users do not reach the graph, the problem could involve indexing reliability, synchronisation, or interface feedback.

These are hypotheses that would need further investigation.

## 6. Illustrative Funnel Analysis

The following example demonstrates how I would compare developer activation before and after releasing the proposed improvement.

| Funnel stage | Before improvement | After improvement |
|---|---:|---:|
| Repository setup started | 100 | 100 |
| Repository detected | 95 | 97 |
| Permissions granted | 80 | 92 |
| Indexing started | 75 | 90 |
| Indexing completed | 60 | 85 |
| Usable graph accessed within 15 minutes | 50 | 75 |

In this hypothetical example, the activation rate increases from 50% to 75%.

This represents an improvement of 25 percentage points, or a 50% relative increase.

The numbers are simulated to demonstrate the measurement approach. They were not collected from Code0 users.

## 7. Product Analytics Events

To measure these outcomes, I would propose tracking the following events.

| Event | When it is recorded |
|---|---|
| repository_setup_started | A developer begins repository setup |
| repository_detected | Code0 identifies a repository |
| sharing_permission_requested | Repository sharing permission is requested |
| sharing_permission_granted | The developer grants permission |
| indexing_started | An indexing attempt begins |
| indexing_stage_changed | The repository moves to another indexing stage |
| indexing_failed | An indexing attempt encounters a failure |
| indexing_retry_clicked | The developer requests another attempt |
| indexing_completed | An indexing attempt completes successfully |
| dependency_graph_viewed | The developer opens the dependency graph |
| repository_status_feedback_submitted | The developer submits feedback about indexing clarity |

### Suggested event properties

- Anonymised user identifier.
- Anonymised repository identifier.
- Indexing attempt identifier.
- Event timestamp.
- Indexing stage.
- Sanitised error category.
- Repository count.
- Indexing duration.
- Experiment group.
- Graph availability status.

I would avoid collecting repository source code, credentials, authentication tokens, local file paths, or other sensitive information through these analytics events.

The telemetry design should be reviewed against the product's privacy requirements.

## 8. A/B Testing Strategy

I would validate the proposed feature through a controlled experiment after confirming its technical feasibility.

### Control group

Developers using the existing repository indexing experience.

### Treatment group

Developers using the improved experience with:

- Repository-level indexing status.
- Clear permission guidance.
- Stage-based progress indicators.
- Actionable error messages.
- Retry functionality.

### Hypothesis

Providing clearer indexing information and recovery options will increase the percentage of new developers who successfully access their first usable dependency graph.

### Experiment design

- Randomly assign eligible new developers to either group.
- Maintain consistent group assignment for each developer.
- Compare both groups using the same metric definitions and observation windows.
- Analyse single-repository and multi-repository users separately.
- Monitor reliability and system performance throughout the experiment.

I would determine the required sample size and experiment duration using actual baseline data, expected effect size, and statistical power.

I would not conclude that the experiment succeeded based only on a small increase in activation without considering statistical uncertainty and guardrail metrics.

## 9. Guardrail Metrics

Improving activation should not negatively affect other parts of the product.

| Guardrail metric | Reason for monitoring |
|---|---|
| Indexing infrastructure load | Prevent excessive resource consumption |
| Duplicate indexing jobs | Ensure retry functionality does not create unnecessary work |
| Extension crash rate | Maintain application stability |
| Indexing failure rate | Ensure reliability does not deteriorate |
| Incorrect ready-state rate | Prevent unavailable repositories from being marked as ready |
| Sensitive telemetry exposure | Protect developer and repository privacy |

Acceptable thresholds should be agreed upon with the engineering team before launching the experiment.

Sensitive information exposure should be treated as a release-blocking issue.

## 10. User Research and Qualitative Feedback

Product analytics can explain where developers encounter problems, but they may not fully explain why those problems occur.

I would complement quantitative measurements with usability testing and developer interviews.

Some questions I would ask include:

- Was it clear whether your repository was being indexed?
- Did you understand what action was required when indexing failed?
- Were you able to recover without restarting VS Code?
- Did the interface help you understand which repositories were ready?
- How confident were you in the information displayed?

I would observe whether developers could complete the indexing process without external assistance.

This would help identify usability problems that may not be visible through analytics alone.

## 11. Post-Release Decision Framework

| Outcome | Recommended decision |
|---|---|
| Activation improves and guardrails remain healthy | Gradually expand the release |
| Activation improves but infrastructure load increases significantly | Optimise retry behaviour before expanding |
| Recovery improves but activation remains unchanged | Investigate other onboarding barriers |
| Users understand indexing better but failures remain frequent | Prioritise underlying indexing reliability |
| No meaningful improvement is observed | Revisit the problem assumptions and interface design |
| Privacy or critical reliability issues are detected | Pause or roll back the release |

This approach would help ensure that product decisions are based on measurable outcomes rather than simply completing the proposed feature.

## 12. Limitations

This measurement plan was developed using observations from my TurfTrack evaluation.

I do not have access to Code0's internal analytics, customer behaviour data, infrastructure metrics, or historical indexing performance.

Therefore:

- The proposed targets are hypothetical.
- The funnel example uses simulated data.
- The analytics events are recommendations, not implemented instrumentation.
- The A/B test has not been conducted.
- The expected improvements have not been experimentally validated.

Actual targets should be established after collecting baseline data and discussing the proposal with the product and engineering teams.

## 13. Conclusion

The main objective of this improvement is to help developers reach Code0's repository intelligence capabilities with less uncertainty and unnecessary troubleshooting.

I would consider the feature successful if more developers access their first usable dependency graph, recover from indexing failures independently, and better understand the availability of their repositories.

At the same time, these improvements should not compromise system reliability or repository privacy.

This measurement plan connects the proposed product requirements with user outcomes and provides a structured approach for evaluating whether the feature delivers meaningful value.

---

**Prepared by:** Jaddu Tejaswi Ratna Satya Lakshmi

**Project:** TurfTrack

**Document type:** Product Success Metrics and KPI Framework

**Status:** Proposed measurement strategy; not experimentally validated

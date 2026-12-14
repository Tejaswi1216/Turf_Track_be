# Product Requirements Document — Repository Indexing and Recovery

## 1. Product Overview

| Parameter | Details |
|---|---|
| Product | Code0 by Frigga |
| Proposed feature | Repository Indexing Transparency and Recovery |
| Document status | Proposed |
| Priority | High |
| RICE score | 96 (illustrative) |
| Prepared by | Jaddu Tejaswi Ratna Satya Lakshmi |

## 2. Background

While evaluating Code0 using my TurfTrack application, I encountered an issue during repository indexing.

After configuring the AI provider and opening the dependency graph, I initially saw zero nodes and zero edges.

It was difficult to understand whether the repository was still being indexed, whether additional permissions were required, or whether something had failed.

I eventually enabled repository sharing, inspected the extension logs, and reloaded VS Code before the graph became available.

Although I was able to continue, the experience made me realise how important clear system feedback is, especially when a developer is using a product for the first time.

Since repository intelligence is an important part of Code0's value, developers should be able to access it without unnecessary troubleshooting.

## 3. Problem Statement

Developers may struggle to understand the current state of repository indexing when the dependency graph is empty or unavailable.

The lack of clear progress indicators, actionable error messages, and recovery options can make it difficult to determine what action is required.

This could delay product activation and reduce confidence in Code0's repository intelligence capabilities.

The problem was directly observed during my evaluation, although its frequency across the wider user base has not been established.

## 4. Target Users

### Primary users

Developers using Code0 for the first time who want to understand an existing codebase.

### Secondary users

- Developers working with multiple repositories.
- Engineering teams onboarding new developers.
- Developers exploring unfamiliar application architectures.
- Existing Code0 users encountering indexing failures.

## 5. User Stories

### First-time developer

As a new Code0 user, I want to understand the current indexing status so that I know when my repository is ready to explore.

### Developer experiencing an indexing failure

As a developer, I want to understand why indexing failed and how to recover so that I can continue without manually investigating extension logs.

### Multi-repository developer

As a developer working with multiple repositories, I want to see the indexing status of each repository independently so that I know which repositories are available for analysis.

### Returning developer

As a returning user, I want to retry an unsuccessful indexing operation without repeating the entire setup process.

## 6. Product Goals

The proposed feature aims to:

- Make repository indexing easier to understand.
- Reduce uncertainty during initial setup.
- Provide actionable recovery options.
- Reduce unnecessary manual troubleshooting.
- Improve developer confidence in repository availability.
- Help developers reach their first usable dependency graph.

## 7. Proposed Solution

I propose introducing a repository indexing status and recovery interface within the existing Code0 Graph panel.

Instead of displaying an empty graph without sufficient context, the interface should explain the current repository state and guide the developer towards the next appropriate action.

The solution should build on the existing indexing system rather than require a complete redesign of Code0's repository intelligence architecture.

## 8. Repository Indexing States

| State | Description | Suggested user action |
|---|---|---|
| Not configured | Required setup is incomplete | Complete setup |
| Permission required | Repository sharing has not been enabled | Review sharing permissions |
| Waiting | Repository is queued for indexing | Wait or view details |
| Indexing | Repository information is being processed | View current progress |
| Synchronising | Repository index is being synchronised | Wait |
| Ready | Repository is available for graph exploration | Explore graph |
| Failed | Indexing encountered an error | View error and retry |
| Outdated | Repository index may no longer reflect current code | Refresh index |

The exact states should be reviewed with the engineering team to ensure they accurately represent the underlying indexing system.

## 9. Proposed User Journey

1. The developer opens a repository in VS Code.
2. Code0 detects the repository.
3. The system checks whether required configuration and permissions are available.
4. If a prerequisite is missing, Code0 explains what is required.
5. Once prerequisites are satisfied, indexing begins.
6. The developer can view the current indexing state.
7. If indexing succeeds, the dependency graph becomes available.
8. If indexing fails, Code0 displays an actionable error message.
9. The developer can retry indexing without restarting the entire setup process.

For multi-repository workspaces, each repository should display its own status.

## 10. Functional Requirements

| ID | Requirement | Priority |
|---|---|---|
| FR01 | Display the current indexing status for each detected repository | Must have |
| FR02 | Explain missing setup requirements or permissions | Must have |
| FR03 | Display meaningful indexing progress or the current processing stage | Must have |
| FR04 | Show understandable error messages when indexing fails | Must have |
| FR05 | Provide a retry option for recoverable indexing failures | Must have |
| FR06 | Clearly indicate when a repository is ready for graph exploration | Must have |
| FR07 | Display independent indexing states for multiple repositories | Must have |
| FR08 | Provide access to relevant diagnostic information | Should have |
| FR09 | Display the last successful indexing time | Should have |
| FR10 | Notify developers when a repository index becomes outdated | Could have |

Progress percentages should only be displayed if the system can calculate them reliably. Otherwise, stage-based progress would be more appropriate.

## 11. Example Interface Content

### Scenario 1: Repository sharing is required

**Repository not indexed**

Code0 needs your permission to index this repository before generating its dependency graph.

Action: Review sharing permissions.

### Scenario 2: Indexing is in progress

**Indexing TurfTrack backend**

Code0 is processing repository files and identifying dependencies.

Action: View indexing details.

### Scenario 3: Connection failure

**Unable to synchronise repository index**

Code0 encountered a connection problem while synchronising the repository index.

Action: Retry indexing.

### Scenario 4: Indexing completed

**Repository ready**

Your repository has been successfully indexed and is available for dependency exploration.

Action: Open dependency graph.

These messages are proposed interface examples, not screenshots of an implemented feature.

## 12. Minimum Viable Product (MVP)

For the initial release, I would focus on solving the core usability problem.

### Included in the MVP

- Repository-level indexing status.
- Missing permission and prerequisite messages.
- Stage-based indexing progress.
- Actionable error messages.
- Manual retry functionality.
- Clear indexing completion status.
- Independent status indicators for multiple repositories.

### Outside the MVP scope

- Complete dependency graph redesign.
- Changes to the AI provider architecture.
- Advanced integration findings dashboard.
- Automated resolution of every indexing failure.
- Major indexing performance optimisations.
- Full redesign of the repository sharing system.

Keeping the initial scope focused would allow the team to validate whether improved transparency and recovery solve the observed problem before investing in larger changes.

## 13. Acceptance Criteria

| ID | Scenario | Expected behaviour |
|---|---|---|
| AC01 | A repository is detected | Its current indexing state is displayed |
| AC02 | Repository sharing is disabled | The interface explains that permission is required and provides an appropriate action |
| AC03 | Indexing is running | The interface displays the current processing stage |
| AC04 | Indexing encounters a recoverable connection failure | An understandable error message and retry option are displayed |
| AC05 | The developer selects retry | A new indexing attempt begins and its status is updated |
| AC06 | Indexing succeeds | The repository is marked as ready and graph exploration becomes available |
| AC07 | Two repositories have different indexing states | Each repository displays its own accurate status |
| AC08 | VS Code is reloaded | The interface retrieves the latest available indexing state |
| AC09 | A repository is successfully indexed but contains no detectable dependencies | The interface explains that no dependencies were found rather than suggesting indexing failed |
| AC10 | Indexing fails | Diagnostic information does not expose credentials, authentication tokens, or sensitive source content |

### Additional reliability requirements

- Retrying should not create unnecessary duplicate indexing jobs.
- A repository should not be marked as ready before its index is available.
- Retrying a failed repository should not interrupt other successfully indexed repositories.
- Error messages should distinguish known causes from unknown failures.

## 14. Success Metrics

I would evaluate the proposed feature using the following metrics.

| Metric | What it measures | Desired direction |
|---|---|---|
| Indexing completion rate | Percentage of started indexing attempts that complete successfully | Increase |
| Time to first usable graph | Time required for a new developer to access their first dependency graph | Decrease |
| Indexing recovery rate | Percentage of recoverable failures followed by successful indexing | Increase |
| Indexing-related support requests | Number of support requests related to indexing and graph availability | Decrease |
| Onboarding completion rate | Percentage of new users completing the required setup steps | Increase |
| Developer confidence | User-reported understanding of repository availability | Increase |

Actual baselines and numerical targets should be established using product analytics and user research.

A separate success metrics document will define measurement methods and proposed targets.

## 15. Risks and Dependencies

| Risk or dependency | Proposed mitigation |
|---|---|
| Existing indexing states may not be exposed to the interface | Review available indexing events with the engineering team |
| Progress information may be inaccurate | Use stage-based progress rather than unreliable percentages |
| Repeated retries may increase system load | Introduce retry limits and prevent duplicate jobs |
| Error messages may reveal sensitive information | Sanitise diagnostic information before displaying it |
| Repository status may become inconsistent across services | Use a consistent repository identifier and authoritative status source |
| The observed problem may affect only a small user segment | Validate frequency through analytics and user interviews |

## 16. Proposed Release Approach

### Stage 1: Discovery and validation

Review indexing-related support requests, observe first-time users, and understand the existing indexing architecture.

### Stage 2: Design and prototype

Create a lightweight interface prototype covering permission requirements, indexing progress, failures, retry, and successful completion.

Conduct usability testing with developers.

### Stage 3: MVP implementation

Introduce repository status indicators, actionable messages, and retry functionality.

Test the experience with both single-repository and multi-repository workspaces.

### Stage 4: Limited release

Release the improvement to a small group of users and monitor indexing completion, recovery, and onboarding behaviour.

### Stage 5: Review and iteration

Compare the results against the baseline and identify remaining usability problems before expanding availability.

## 17. Open Questions

Before moving into implementation, I would discuss the following questions with the product and engineering teams:

- What indexing states are currently available internally?
- What are the most common causes of indexing failures?
- Can the system distinguish local indexing failures from backend synchronisation failures?
- How frequently do developers encounter empty dependency graphs?
- Can indexing be retried independently for each repository?
- What telemetry can be collected without exposing sensitive repository information?
- What is the current time to first usable dependency graph?

These questions remain open because I do not have access to Code0's internal systems or product analytics.

## 18. Final Recommendation

During my evaluation, Code0 demonstrated useful repository intelligence and cross-repository analysis capabilities.

However, the initial indexing experience made it difficult to understand when those capabilities were available.

I would prioritise improving the visibility and recoverability of repository indexing because it addresses a foundational part of the developer journey.

The goal is not simply to introduce another progress indicator. It is to help developers understand what the product is doing, what action is required, and when they can confidently begin exploring their codebase.

I would validate the problem with additional users, review technical feasibility with the engineering team, and measure the improvement before expanding the feature's scope.

---

**Prepared by:** Jaddu Tejaswi Ratna Satya Lakshmi

**Project:** TurfTrack

**Document type:** Proposed Product Requirements Document

**Status:** Independent product recommendation; not an official Code0 roadmap commitment

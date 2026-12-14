# Code0 — A Hands-on Product Evaluation Using TurfTrack

## 1. Introduction

I wanted to understand how Code0 could help developers work with existing codebases, especially when an application has multiple repositories and interconnected features.

Instead of building a new project just to test the tool, I decided to use TurfTrack, a turf booking and payment management application that I had previously developed.

Since TurfTrack has separate frontend and backend repositories, it provided a practical environment to explore Code0's architecture understanding, dependency mapping, feature planning, and cross-repository analysis capabilities.

My objective was not just to explore the available features, but also to understand where the product delivers value and where the developer experience could be improved.

## 2. Project and Evaluation Setup

| Parameter | Details |
|---|---|
| Application | TurfTrack |
| Product evaluated | Code0 by Frigga |
| Development environment | VS Code |
| Operating system | Windows |
| AI provider | GitHub Copilot |
| Frontend | React and TypeScript |
| Backend | Node.js and Express |
| Database | Supabase |
| Payment gateway | Razorpay |

### Project repositories

- [TurfTrack Frontend](https://github.com/Tejaswi1216/Turf-Track_fe)
- [TurfTrack Backend](https://github.com/Tejaswi1216/Turf_Track_be)

## 3. What I Wanted to Evaluate

I focused on five main questions throughout this evaluation:

- How easy is it for a new developer to get started with Code0?
- Can it understand and explain an existing codebase?
- Can it turn an incomplete feature idea into an actionable implementation plan?
- How much control does a developer have over the AI agent?
- Can it identify dependencies and integration problems across multiple repositories?

## 4. My Onboarding Experience

Getting started with Code0 was relatively straightforward, although I encountered some friction during the initial setup.

After installing the extension, I selected GitHub Copilot as my AI provider. However, I needed to install and authenticate the Copilot CLI separately before I could start interacting with the agent.

Another issue appeared when I opened the dependency graph. It initially displayed zero nodes and zero edges, and it was not immediately clear whether indexing was still in progress or something had gone wrong.

I enabled repository sharing and checked the extension logs. The logs showed that a local index had been created, but there were also backend communication failures.

After reloading the VS Code window, the graph became available. I could not establish the exact cause of the initial issue.

### What I would improve

From a new user's perspective, a guided setup checklist would make the onboarding experience easier.

Instead of showing an empty graph, Code0 could communicate whether the repository is waiting for permission, being indexed, experiencing a connection problem, or ready to use.

This would help developers understand what to do next without having to investigate extension logs.

## 5. Understanding an Existing Codebase

My first test was to ask Code0 to explain the TurfTrack backend architecture without modifying any files.

The agent provided a detailed explanation of the authentication flow, booking process, database interactions, payment integration, and administrative functionality.

What I found useful was that the response included relevant source file references rather than providing only a general architectural explanation.

| Metric | Observed result |
|---|---:|
| Response time | 2 minutes 22 seconds |
| Reported tokens | 67k |
| Tool calls | 36 |

For someone joining an unfamiliar project, this type of explanation could serve as a useful starting point before manually exploring the codebase.

However, I did not independently verify every architectural detail in the response.

## 6. Exploring Dependency Graphs

Once indexing was complete, I explored the module-level and file-level dependency graphs.

The backend module graph contained seven nodes and twelve edges. I could select individual files and inspect their incoming and outgoing dependencies.

Code0 also identified application features and API routes automatically.

| Metric | Observed result |
|---|---:|
| Module graph nodes | 7 |
| Dependency edges | 12 |
| Detected feature groups | 5 |
| Detected API routes | 41 |
| Route files | 7 |

I liked the idea of understanding a repository visually instead of navigating through multiple folders and files.

However, some labels and connections overlapped, making parts of the graph difficult to read.

For larger projects, graph filtering, clearer labels, and better access to dependency evidence could make this feature more useful.

## 7. Testing AI-Assisted Feature Planning

To understand Code0's planning capabilities, I introduced a hypothetical feature for TurfTrack:

> Customers should receive an email reminder one hour before their scheduled turf booking.

I intentionally kept the initial requirement simple and asked Code0 to analyse the existing architecture, clarify requirements, and prepare a plan without implementing anything.

What interested me was that the agent did not immediately start writing code. Instead, it asked four questions about the feature.

| Requirement | Final decision |
|---|---|
| Booking timezone | Single configured timezone |
| Late booking confirmation | Send the reminder immediately |
| Eligible customers | All confirmed, non-cancelled bookings |
| System reliability | Support multiple instances and restarts |

For this scenario, I assumed an India-focused deployment using Asia/Kolkata as the configured timezone.

These questions were relevant because the original requirement did not explain how the feature should behave in these situations.

For example, limiting reminders to paid bookings would exclude customers who had confirmed reservations but selected cash payments.

The discussion helped turn a simple feature idea into a more clearly defined requirement.

### Requirement gathering performance

| Metric | Observed result |
|---|---:|
| Response time | 42 seconds |
| Reported tokens | 71k |
| Tool calls | 12 |
| Clarification questions | 4 |

The reminder feature was chosen for evaluation purposes and was not based on actual customer research.

## 8. Reviewing the Implementation Plan

After I answered the clarification questions, Code0 generated a detailed implementation plan.

The plan covered the affected files, database changes, email delivery, scheduling, edge cases, testing, acceptance criteria, and rollback.

It also divided the implementation into three dependent tasks:

1. Create persistent reminder claims.
2. Implement reminder delivery.
3. Document reminder operation.

One particularly useful observation was that Code0 identified the possibility of duplicate emails if delivery succeeded but the database failed to record that success.

It also considered cancelled bookings, late confirmations, server restarts, and multiple backend instances.

These were important technical scenarios that were not explicitly mentioned in my original feature request.

### Planning performance

| Metric | Observed result |
|---|---:|
| Plan generation time | 1 minute 1 second |
| Reported tokens | 67k |
| Tool calls | 2 |
| Implementation tasks | 3 |

### What could be improved

Although the plan was technically detailed, some acceptance criteria could have been more specific.

For example, the polling interval and maximum retry count were not clearly defined.

I also noticed that the verification strategy included database and email testing, while the command approval preview only listed `node --test`.

Making these details more explicit would help developers understand exactly what they are approving and how the implementation will be validated.

## 9. Human Approval and Developer Control

One of the features I appreciated was Code0's approval mechanism.

Before implementation, the agent presented the complete plan along with the proposed commands and waited for human approval.

This allowed me to review the approach, risks, and acceptance criteria before deciding whether the agent should proceed.

I intentionally left the implementation plan unapproved because my objective was to evaluate the planning experience rather than build the feature.

I also independently checked the repository using:

```bash
git status
```

The result was:

```text
On branch code0-product-analysis
nothing to commit, working tree clean
```

This confirmed that no uncommitted changes remained in the backend repository after the planning workflow.

I did not independently check for unexpected commits.

### Usability observations

The work item initially did not open when I selected it, although the plan became accessible later.

Its title also referred to the backend architecture rather than the booking reminder feature.

These are relatively small usability issues, but accurate naming and clear navigation become more important when developers are managing multiple work items.

## 10. Exploring Cross-Repository Intelligence

Since TurfTrack has separate frontend and backend repositories, I wanted to see whether Code0 could understand how they interact.

I added both repositories to the same VS Code workspace and explored the combined dependency graph.

Code0 identified four inferred connections and provided an option to verify them.

| Metric | Before verification | After verification |
|---|---:|---:|
| Repositories | 2 | 2 |
| Graph nodes | 11 | 11 |
| Dependency edges | 18 | 18 |
| Inferred connections | 4 | 4 |
| Connections marked verified | 0 | 4 |

All four inferred connections were marked as verified by Code0.

However, this does not establish that every connection was independently proven to be accurate.

I would find this feature more trustworthy if each verified connection included easily accessible source-code evidence explaining why the relationship exists.

## 11. Cross-Repository Impact Analysis

Next, I asked Code0 to trace the complete booking workflow across the frontend and backend.

I also asked it to identify which frontend components would be affected if the backend booking API response structure changed.

The agent traced the workflow from turf discovery and slot selection to checkout, payment verification, database operations, and booking management.

It identified relevant frontend components, API calls, backend routes, and shared response contracts.

More importantly, it reported four potential integration issues in my existing application.

| Finding | Potential impact |
|---|---|
| Pay-later API endpoint mismatch | Customers may be unable to complete pending payments |
| Payment amount unit inconsistency | Incorrect payment amount handling |
| Owner booking incompatibility | Owner booking requests may fail |
| Additional booking route with stub payment | Inconsistent booking experience |

### Observed performance

| Metric | Result |
|---|---:|
| Response time | 2 minutes 31 seconds |
| Reported tokens | 118k |
| Tool calls | 49 |

During this analysis, I noticed that the agent initially struggled to retrieve repository information.

It also reported that the indexed dependency graph covered only the backend, even though the combined graph was visible in the interface.

The agent eventually used source-code inspection to complete the analysis.

This suggests that improving consistency between the graph interface and the agent's repository context could make cross-repository workflows more reliable.

## 12. Independently Validating a Finding

Rather than accepting all AI-generated findings as correct, I decided to manually verify the pay-later API mismatch.

### Frontend

File: `Turf-Track_fe/src/hooks/useBooking.ts`

Line 85:

```typescript
/api/bookings/${bookingId}/pay-later
```

### Backend

File: `Turf_Track_be/src/routes/paymentRoutes.js`

Line 343:

```javascript
router.post('/:id/pay-later', auth(), async (req, res) => {
```

File: `Turf_Track_be/server.js`

Line 31:

```javascript
app.use('/api/payments', paymentRoutes);
```

### Result

| Component | API endpoint |
|---|---|
| Frontend | POST /api/bookings/:id/pay-later |
| Backend | POST /api/payments/:id/pay-later |

The frontend request does not match the identified backend payment endpoint.

I independently verified this inconsistency through source-code inspection.

This was the most valuable finding from my evaluation because Code0 helped identify an integration issue in an application I had already developed.

From a business perspective, this issue could prevent customers from completing pending payments and potentially delay revenue collection for turf owners.

I did not perform runtime testing, so the actual customer-facing failure and business impact remain unverified.

The other three integration findings were also not independently validated.

## 13. Performance Observations

The following measurements were recorded during my interactions with Code0.

| Activity | Time | Reported tokens | Tool calls |
|---|---:|---:|---:|
| Architecture analysis | 142s | 67k | 36 |
| Requirement gathering | 42s | 71k | 12 |
| Implementation planning | 61s | 67k | 2 |
| Cross-repository analysis | 151s | 118k | 49 |

The cross-repository analysis required the most time and reported tokens among the activities I tested.

This made me interested in how Code0 retrieves repository context and whether that process could be made more efficient.

However, these are individual observations rather than controlled benchmarks. I cannot conclude that Code0 is slower, faster, or more expensive than competing tools based on these results alone.

## 14. Product Improvement Opportunities

Based on my experience, I identified the following opportunities.

| ID | Proposed improvement | Priority |
|---|---|---|
| P01 | Guided onboarding and automatic prerequisite detection | High |
| P02 | Clear indexing progress and recovery options | High |
| P03 | Consistent repository context across the graph and agent | High |
| P04 | Better alignment between verification steps and command permissions | High |
| P05 | Source evidence for verified dependencies | High |
| P06 | Improved graph readability | Medium |
| P07 | More accurate work-item naming | Medium |
| P08 | Optional trusted read-only command permissions | Medium |
| P09 | More efficient context retrieval | Medium |
| P10 | Structured dashboard for detected integration issues | Medium |
| P11 | More measurable acceptance criteria | Medium |

I assigned these preliminary priorities based on the potential impact on developer onboarding, reliability, trust, and usability.

They would need further customer research and engineering feasibility assessment before becoming roadmap commitments.

## 15. Evaluation Limitations

This evaluation was conducted using one application, two repositories, and one AI provider.

I did not conduct formal user interviews, controlled performance benchmarks, or runtime payment testing.

Only one of the four reported integration issues was independently verified through source-code inspection.

I also did not measure actual developer productivity improvements or customer satisfaction.

Therefore, the findings represent my hands-on experience with Code0 rather than a comprehensive assessment of its performance across different development environments.

## 16. Final Thoughts

What stood out to me about Code0 was its ability to combine repository understanding, visual dependency mapping, feature planning, and human approval within the developer's workflow.

The requirement-gathering experience was particularly interesting from a product management perspective. It showed how an AI tool can help identify gaps in a feature request before development begins.

The cross-repository analysis was equally valuable because it helped me discover a source-verifiable integration inconsistency in TurfTrack.

At the same time, my experience highlighted the importance of onboarding clarity, indexing transparency, reliable context retrieval, and evidence-backed AI outputs.

If I were prioritising the next set of product improvements, I would focus first on making the initial setup more predictable and helping developers understand and trust the information generated by the product.

This evaluation helped me look at an AI developer tool not only from a software development perspective, but also from the perspective of user experience, product reliability, feature prioritisation, and business value.

---

**Evaluated by:** Jaddu Tejaswi Ratna Satya Lakshmi

**Project:** TurfTrack

**Evaluation type:** Independent hands-on product case study

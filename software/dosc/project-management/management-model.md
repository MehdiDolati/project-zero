# Certus Project Management Model

**Status:** Accepted — Initial Design  
**Date:** 2026-12-01  
**Scope:** Product and project management workflow for Certus  
**Implementation Status:** Design agreed; GitHub configuration pending

---

## 1. Purpose

This document records the agreed approach for managing Certus as a software product, using GitHub as the central workspace for product planning, work tracking, and engineering delivery.

The primary objectives are:

- Keep product and engineering work visible in one place.
- Maintain project context alongside the source code.
- Make it easy to resume work after interruptions.
- Separate product planning from technical implementation details.
- Avoid unnecessary tools, processes, and automation.

**Guiding principle:** Start with existing GitHub capabilities. Introduce additional tooling or automation only when a demonstrated need justifies it.

## 2. Tool Responsibilities

| Tool | Responsibility |
|---|---|
| GitHub Projects | Product backlog, prioritization, planning, roadmap, and work visibility |
| GitHub Issues | Trackable work items and their lifecycle |
| Spec-Kit | Feature specifications, implementation plans, and engineering tasks |
| Git Repository | Source of truth for code, documentation, and technical decisions |

Spec-Kit tasks do not automatically become GitHub Issues. Only tasks requiring independent tracking or management should be promoted to Issues.

Agent execution monitoring will be designed separately. Agent runtime status must not be confused with the lifecycle status of a Work Item.

## 3. Work Item Model

The initial work item types are:

| Type | Definition |
|---|---|
| Epic | A significant product area or broad capability, realized through one or more Features |
| Feature | An independent, recognizable, and evaluable product capability |
| Task | An executable unit of work requiring independent tracking |
| Bug | A defect requiring investigation or correction |
| Chore | Maintenance or technical-quality work that does not directly deliver a new product capability |
| Spike | Time-boxed research or exploration intended to reduce uncertainty and produce evidence or a decision |

### 3.1 Hierarchy

The primary hierarchy is:

Epic → Feature → Task

Additional rules:

- An Epic may initially contain only one Feature.
- A Feature must represent an independently evaluable capability.
- Not every Spec-Kit task needs to become a GitHub Issue.
- Bug, Chore, and Spike are work item types, not hierarchy levels.
- These items may exist independently or be associated with a relevant Epic or Feature.
- No Initiative layer will be introduced initially. It can be reconsidered if several Epics later need coordination under a broader strategic objective.

The GitHub Project itself represents the Certus product. A separate Product-level Issue is unnecessary.

## 4. Work Item Lifecycle

The shared Status field will initially use these values:

| Status | Meaning |
|---|---|
| Backlog | Recorded but not selected for execution |
| Ready | Sufficiently defined and ready to be started |
| In Progress | Work has started |
| In Review | Output is awaiting review or approval |
| Done | Acceptance conditions have been met |
| Cancelled | Work is no longer planned |

Rules:

- In Review is used when the nature of the work requires review; it is not mandatory for every item.
- Blocked is represented by a Label, not a Status.
- The Blocked label preserves the item's lifecycle state.
- The reason for a blocker should be documented in the Issue.
- Status transitions are manual initially.
- Automation may be introduced later if a real operational need is demonstrated.

Epic status should represent the overall progress of its underlying work, rather than simply copying the status of one child item.

Agent execution states, such as Running, Waiting for Approval, Failed, and Completed, are separate from Work Item Status.

## 5. Priority Model

The initial Priority field uses four levels:

| Priority | Meaning |
|---|---|
| P0 — Critical | Requires immediate attention |
| P1 — High | Important and should be prioritized |
| P2 — Medium | Normal priority |
| P3 — Low | Lower priority or deferrable |

Priority represents importance, not an unconditional execution order. Dependencies, readiness, and available capacity must also be considered.

## 6. Estimation and Planning

### 6.1 Estimate

Estimate is measured in hours.

It represents the expected active effort required to complete the work, excluding waiting time.

Examples:

- A task estimated at 3 hours may span two calendar days if it involves waiting for feedback or approval.
- Estimate is not elapsed calendar duration.
- For a Spike, Estimate represents the time-box budget rather than a guaranteed completion time.

Parent and child estimates must not be summed together when this would double-count the same work.

Parent-level estimates may initially be approximate and refined as work is decomposed.

### 6.2 Actual Effort

Actual Effort will not be recorded initially.

The team may reconsider this decision if actual effort data becomes useful for estimate calibration or delivery forecasting.

### 6.3 Iterations

The planning iteration length is two weeks.

Iterations provide a planning and review window, not an unconditional delivery commitment.

At the beginning of an iteration:

1. Select sufficiently defined and prioritized work.
2. Review estimates against available capacity.
3. Assign selected items to the iteration.
4. Track progress through Work Item Status.

At the end of an iteration, review completed work and carry forward unfinished work where appropriate.

No Velocity, Burndown, or mandatory Scrum ceremonies are required initially.

## 7. Target Dates

Target Date is used selectively:

- Features: use when a delivery target has been planned.
- Epics: use only when a meaningful broader target exists.
- Tasks and other work item types: no Target Date by default.

A Target Date is a planning target, not a guarantee.

Start Date will not be introduced initially.

## 8. GitHub Project Fields

The initial field model is:

| Field | Type | Purpose |
|---|---|---|
| Title | Built-in | Work item title |
| Type | Single Select | Epic, Feature, Task, Bug, Chore, Spike |
| Status | Single Select | Shared lifecycle |
| Priority | Single Select | P0–P3 |
| Assignees | Built-in | Human or Agent responsibility |
| Parent issue | Built-in | Hierarchical relationship |
| Labels | Built-in | Blocked and other classifications |
| Estimate | Number | Estimated active effort in hours |
| Iteration | Built-in | Two-week planning period |
| Target Date | Date | Selective delivery target |

The following information belongs in Issue descriptions rather than separate Project fields:

- Objective and scope
- Acceptance Criteria
- Spec-Kit references and links
- Dependencies
- Blocker explanations
- Relevant decisions and supporting documentation

Start Date, Actual Effort, and Agent Run ID/status are deferred.

## 9. Planning Horizons

Planning is organized into three horizons:

1. **Product Backlog:** All known Epics and Features, prioritized without requiring delivery dates.
2. **Roadmap:** Selected Epics and Features with meaningful Target Dates.
3. **Iteration:** Work selected for a two-week execution window, considering estimates and capacity.

These are different views of the same GitHub Project, not separate projects.

## 10. Initial Project Views

The initial GitHub Project should provide:

| View | Layout | Purpose |
|---|---|---|
| Product Backlog | Table | Product-level prioritization |
| Execution Board | Board | Current work by Status |
| Roadmap | Roadmap | Planned Feature and Epic delivery |
| Iteration Planning | Table | Iteration scope, estimates, and assignments |
| All Work Items | Table | Complete searchable work inventory |

An Agent Activity view is deferred until the Agent execution model is designed.

## 11. Deferred Decisions

The following are intentionally not part of the initial implementation:

- Initiative hierarchy
- Actual Effort tracking
- Start Date field
- Agent execution status integration
- Automated Status transitions
- Automated synchronization between every Spec-Kit task and GitHub Issue
- Velocity and Burndown reporting
- Additional project-management tools or extensions

These decisions may be revisited when actual usage demonstrates a need.

## 12. Implementation Status and Next Steps

The model above represents the agreed initial design. It does not imply that the GitHub Project has already been configured.

Implementation should proceed incrementally:

1. Finalize GitHub Issue templates for each Work Item type.
2. Validate the hierarchy and required metadata.
3. Configure the GitHub Project fields.
4. Create the initial Project views.
5. Define the relationship between Feature Issues and Spec-Kit artifacts.
6. Test the workflow with a small number of real work items.
7. Revisit deferred decisions only when justified by experience.

---

**Decision principle:** Keep the management model lightweight, visible, and maintainable. The process should support product development, not become a separate product to maintain.

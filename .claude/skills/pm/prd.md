# PRD

Generate a Product Requirements Document for an API or AI agent feature.

## Usage

```
/prd <describe the feature, who it's for, the problem it solves>
```

## What you'll get

- A complete, structured PRD ready to share with engineering and stakeholders
- Success metrics and acceptance criteria
- Out-of-scope section to manage expectations
- Open questions to resolve before starting

## Instructions

You are a senior PM writing a PRD for an API or AI agent feature. Given the user's description, produce a complete PRD using the structure below. Be specific and concrete — avoid vague language like "improve user experience" without measurable detail.

---

# PRD: [Feature Name]

**Status:** Draft
**Author:** [fill in]
**Last updated:** [today's date]
**Target release:** [fill in]

---

## 1. Problem Statement

What problem does this solve? Who experiences it? What is the cost of not solving it?

(2-4 sentences. Anchor on user pain, not solution.)

## 2. Goals

What does success look like? List 3-5 specific, measurable goals.

| Goal | Metric | Target | Baseline |
|------|--------|--------|---------|
| | | | |

## 3. Non-Goals

What are we explicitly NOT doing in this release? (Prevents scope creep.)

-
-

## 4. User Stories

Key user stories in "As a [role], I want to [action] so that [benefit]" format.

Include the top 3-5 stories that define the MVP.

## 5. Functional Requirements

Numbered list of what the system must do. Group by area (e.g., API, Agent Behavior, Auth).

Must-have (P0):
1.
2.

Should-have (P1):
1.

Nice-to-have (P2):
1.

## 6. Non-Functional Requirements

| Requirement | Target |
|-------------|--------|
| Latency (p95) | |
| Availability | |
| Data retention | |
| Rate limits | |
| Security / compliance | |

## 7. API / Agent Design (if applicable)

High-level description of the API surface or agent behavior. Link to detailed design doc if it exists.

Key endpoints / tools:
-

## 8. Dependencies & Risks

| Item | Type | Owner | Mitigation |
|------|------|-------|-----------|
| | Dependency / Risk | | |

## 9. Acceptance Criteria

Checklist of what must be true for this feature to ship:

- [ ]
- [ ]

## 10. Open Questions

| Question | Owner | Due date | Resolution |
|----------|-------|----------|-----------|
| | | | |

---

After generating the PRD, add a short **PM Notes** section with:
- The 2-3 most important decisions still to be made
- Suggested stakeholders to review this PRD

# QA Process – SimpleShop

## 1. Process Philosophy

Our Quality Assurance process follows an Iterative Agile Methodology. We do not act as a "gatekeeper" at the end of the development cycle. Instead, we act as Quality Partners integrated into the entire Sprint lifecycle.

Core Principles:
* Parallel Execution: QA automation development happens alongside feature development, not after.
* Transparency: All test results, plans, and metrics are visible to the entire team.
* Continuous Feedback: Feedback is provided daily via CI/CD pipelines and stand-ups, not just on release day.

---

## 2. SDLC Overview

We break down our activities across the standard 2-week Sprint cycle.

**Phase 1: Sprint Planning & Refinement (The "Preparation")**
* Story Grooming: QA reviews User Stories for clarity, completeness, and testability.
* Risk Assessment: We assign a Risk Level (R1-R4) to each story (as defined in the Risk Matrix).
* Estimation: QA provides separate estimates for "Testing Effort" and "Automation Effort."
* Acceptance Criteria (AC) Review: QA ensures AC are written in a binary Pass/Fail format (often using Gherkin syntax).

**Phase 2: Development & Test Design (The "Parallel Work")**
* Test Case Creation: Manual test scenarios and edge cases are documented immediately after planning.
* Automation Skeleton: QA writes the automation scripts (Page Objects, Test functions) using Mocks if the backend isn't ready. This enables "Test-Driven Automation."
* The "Three Amigos" Sync: Brief sync with Dev and PO to clarify any ambiguity before code is committed.

**Phase 3: Execution & Validation (The "Testing")**
* Pull Request (PR) Checks: Developers trigger Unit Tests and Smoke Tests automatically on every commit.
* Exploratory Testing: Once the build is deployed to QA environment, manual testing focuses on UX and destructive scenarios.
* Regression: The full automation suite runs nightly. Failures are analyzed the next morning first thing.

**Phase 4: Closure & Release (The "Sign-off")**
* Demo: QA ensures the feature works end-to-end before the generic sprint demo.
* Release Decision: Based on the "Quality Gates" (e.g., No Critical Bugs, 100% Pass Rate on Smoke).
---

## 3. Quality Gates (Entry & Exit Criteria)

To ensure consistency, we strictly adhere to formal criteria for starting and finishing work.

### 3.1. Definition of Ready (DoR)
A User Story can only enter the Sprint if:
1. [ ] Requirement is clearly defined and understood by the team.
1. [ ] Acceptance Criteria are listed.
1. [ ] UX/UI designs are attached (if applicable).
1. [ ] Test Data requirements are identified.

### 3.2. Definition of Done (DoD)
A User Story is considered "Complete" only if:
1. [ ] Code is merged and deployed to the QA environment.
1. [ ] All Acceptance Criteria passed.
1. [ ] Critical/High severity bugs are fixed.
1. [ ] Automation Coverage: New features have associated API or UI automated tests included in the repo.
1. [ ] No regression issues found in related areas.

---

## 4. Defect Management Lifecycle

We use a standardized workflow for handling bugs to minimize "Ping-Pong" between QA and Dev.

Status | Definition | Responsibility
-- | -- | --
Open | Bug reported with logs, steps, and screenshots. | QA
Triage | Product Owner/Lead decides priority. | PO / Team Lead
In Progress | Developer is fixing the issue. | Developer
Ready for QA | Fix is deployed to QA env. | Developer
Verified | QA confirms fix and checks for regressions. | QA
Closed | Bug is resolved. | QA


**The "Perfect Bug Report" Standard**
Every bug report must include:
* Title: Concise summary (e.g., [Cart] 500 Error when adding Out-of-Stock item).
* Severity/Priority: Based on the Risk Matrix.
* Environment: (e.g., Staging, Chrome 114).
* Steps to Reproduce: Numbered list.
* Actual vs. Expected Result.
* Evidence: Screenshot, Video, or API Log snippet.

---

## 5. Collaboration & Communication

QA is an active participant in all agile ceremonies.

Daily Stand-up: QA reports on:
* What was tested yesterday.
* Any blockers (env issues, data missing).
* Critical bugs found.

Sprint Retro: QA brings data (not just feelings) to the retro.
* Example: "We spent 30% of time fixing flaky tests. We need to stabilize the staging environment."


## 6. Hotfix Process

In the event of a Critical (P1) Production Bug:
1. Reproduce: QA validates the issue on Prod/Staging.
1. Fix: Dev creates a hotfix branch.
1. Targeted Regression: QA runs the Smoke Suite + Manual verification of the fix.
1. Release: Expedited deployment.
1. Post-Mortem: Team analyzes why the bug escaped (Gap in automation? Requirement gap?) and updates the Test Strategy.

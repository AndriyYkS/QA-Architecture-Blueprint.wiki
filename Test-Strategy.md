# Test Strategy – SimpleShop

## 1. Purpose & Scope

This document serves as the Master Test Plan and single source of truth for the Quality Assurance strategy of the SimpleShop platform.

The primary objective is to:

* Define the scope of testing (what is and isn't tested).
* Establish the quality standards and gates for delivery.
* Align testing activities with business risks and priorities.
* Outline the integration of manual and automated efforts within the SDLC.

This strategy is a living document, evolved through continuous feedback loops from Retrospectives and Production Metrics.

---

## 2. Product Overview (System Under Test)

SimpleShop is a reference E-commerce application designed to simulate real-world business flows.

Core Domains:

* Identity: User Registration, Authentication (SSO), Profile Management.
* Catalog: Product listing, Search, Filtering, Product Details (PDP).
* Sales: Shopping Cart management, Checkout flow, Payment simulation. 
* History: Order placement and history tracking.

Target Audience: General public (B2C). Key Quality Attribute: High reliability of the Checkout flow is the critical success factor.

---

## 3. Strategic Testing Goals

Our testing approach is driven by value and risk mitigation.


Goal | Description | Metric
--   | --          | --
Protect Revenue | Ensure 100% reliability of the "Checkout" and "Payment" flows. | Critical Bug Rate in Prod = 0
Shift-Left | Detect logic and requirement defects before code is committed. | Defect Removal Efficiency (DRE)
Accelerate Feedback | Provide developers with automated feedback in <15 mins. | CI Pipeline Duration
Maximize ROI | Automate stable, high-value regression scenarios; use manual testing for exploration. | Automation Coverage %

***


The key testing goals:

- Ensure **reliable core flows** (login → product → cart → checkout).
- Detect issues **early** (shift-left).
- Use automation where it delivers the **most value**.
- Provide fast, actionable feedback through **CI/CD**.
- Maintain sustainable, measurable **test health**.

---

## 4. The Testing Pyramid & Levels

We adhere to the Test Pyramid principle to ensure a fast, stable, and maintainable suite.

* Unit Tests (L1): (Dev Owned) Isolated tests for individual functions/classes. Target: ~70% of total test volume.
* Integration/API Tests (L2): (QA/Dev Shared) Testing business logic via REST API endpoints without UI. Target: ~20% coverage.
* E2E/UI Tests (L3): (QA Owned) Simulating real user journeys via the browser. Target: ~10% (Critical paths only).
* Exploratory Testing: (QA Owned) Manual sessions focusing on edge cases, UX, and complex destructive testing.

---

## 5. Risk-Based Testing Approach

We do not test everything equally. Testing depth is determined by the Risk Matrix (Impact vs. Probability).

* R1 (Critical): Blocks revenue or data integrity (e.g., Login, Payment).
* * Strategy: 100% Automated coverage (UI + API), run on every PR.
* R2 (High): Major functionality (e.g., Add to Cart, Search).
* * Strategy: Automated API coverage, Smoke UI tests.
* R3 (Medium): Minor UI glitches, non-blocking issues (e.g., Styling, Sorting).
* * Strategy: Manual regression, opportunistic automation.
* R4 (Low): Rare edge cases.
* * Strategy: Manual exploratory testing only.

(Detailed mapping available in the [Risk Matrix](https://github.com/AndriyYkS/QA-Architecture-Blueprint/wiki/Risk-Matrix-&-Prioritization-Strategy) page).

---

## 6 Test Types & Techniques

Functional Testing
* Smoke Testing: A subset of 10-15 critical tests ensuring the build is stable. Gated in CI.
* Regression Testing: Full suite verifying that new changes haven't broken existing functionality.
* Sanity Testing: Focused testing of a specific fixed bug or new feature.

Non-Functional Testing (NFT)
* Performance: Basic load testing on API endpoints (Response time baselines).
* Security: Basic vulnerability scans (OWASP Top 10 sanity checks).
* Accessibility: Automated axe-core scans for WCAG compliance.

---

## 7. Manual vs. Automation Split


Manual Testing Focus | Automation Focus
--                   | --
Exploratory: Unscripted discovery of unknowns. | Regression: Repetitive, stable scenarios.
Usability (UX): "Look and feel" verification. | Smoke: Build verification.
One-time Checks: Non-reproducible edge cases. | Data Setup: Creating preconditions for testing.
Visuals: Complex layout verification (unless utilizing Visual Regression tools). | API Logic: Backend validation.

Artifacts for manual testing are stored in the /manual/test-plans directory.

---

## 8. Automation Architecture Overview

The automation framework is built for scalability and ease of use.

* Language: Python 3.11+
* Core Library: Playwright (for reliable, asynchronous UI interactions).
* Design Pattern: Page Object Model (POM) with Fluent Interface.
* Test Runner: Pytest.
* Reporting: Allure.

(Full technical details in the [Test Architecture](https://www.google.com/search?q=./Test-Architecture) page).

---

## 9. Data & Environment Strategy

Environments
* QA: Stable environment for regression and automation.
* Staging: Pre-prod environment (mirror of Prod data) for final acceptance.

Test Data Management (TDM)
* We avoid hardcoded data.
* Static Data: Config files for environment URLs and user roles.
* Dynamic Data: Using Faker and API calls to generate fresh users/orders specifically for each test execution to ensure isolation.

---

## 10. Defect Management & Traceability

All defects are tracked in the Issue Tracking System (Jira/GitHub Issues).Traceability Chain:Requirement (User Story) $\rightarrow$ Acceptance Criteria $\rightarrow$ Test Case $\rightarrow$ Automated Script $\rightarrow$ Execution Result.

---

## 11. Success Metrics (KPIs)

We measure the "Health" of QA using the following metrics (detailed in [Metrics & Test Health](https://www.google.com/search?q=./Metrics-%26-Test-Health)):

* Automation Stability: Pass rate > 95% (excluding real bugs).
* Test Flakiness: < 1% flaky tests.
* Execution Time: Full Regression < 30 mins (via parallelism).
* Bug Leakage: % of bugs found in Prod vs. Lower Environments.

---

## 12. Continuous Improvement

This strategy is reviewed quarterly or after major architectural changes in the product. Updates are driven by:

* Post-Mortem / RCA (Root Cause Analysis) meetings.
* Changes in Business Goals.
* Evolution of the Tech Stack.

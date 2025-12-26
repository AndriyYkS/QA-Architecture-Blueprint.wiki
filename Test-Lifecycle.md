# Test Lifecycle (STLC) – SimpleShop

## 1. Purpose

The Software Testing Lifecycle (STLC) defines the specific phases of testing designed to ensure that quality goals are met. In the SimpleShop ecosystem, the STLC is not a linear path but a continuous loop that feeds back into the development cycle, ensuring that testing is synchronized with the SDLC.

---

## 2. STLC Phases & Core Activities

The following diagram illustrates the flow of testing activities from initial requirement analysis to final closure.
![alt](https://encrypted-tbn1.gstatic.com/licensed-image?q=tbn:ANd9GcTUIcBLes8t8uYcgMAUAVEgpg25MTgp65PC6LqF2e6zNvTrl3bTeQWL5Xr8cDFUhwEo6ijksxBHtZn8Z_jo-H7MOE5u7zxNf-UpIA1UBVYekfa7nkA)

2.1. Requirement Analysis (Shift-Left)
* Goal: Evaluate requirements from a testing perspective to identify ambiguities.
* QA Action: Participate in "Three Amigos" sessions to refine Acceptance Criteria (AC).
* Exit Criteria: Signed-off requirements with clear, testable AC.

2.2. Test Planning
* Goal: Define the strategy, scope, and resource allocation.
* QA Action: Perform a Risk Assessment (R1–R4) for each feature and define the Automation/Manual split.
* Exit Criteria: Approved Test Plan/Strategy and Risk Matrix updates.

2.3. Test Design & Development
* Goal: Create detailed test cases and scripts.
* QA Action:
* * Manual: Create exploratory charters and edge-case checklists.
* * Automation: Develop Page Objects and Test Methods (Page Object Model).
* Exit Criteria: Test scripts ready for execution; Review of code-under-test complete.

2.4. Test Environment Setup
* Goal: Ensure the SUT (System Under Test) is ready for validation.
* QA Action: Configure environment variables, API base URLs, and seed the database with test data.
* Exit Criteria: "Green" Environment Health Check.

2.5. Test Execution
* Goal: Execute tests and log results.
* QA Action: Run CI/CD pipelines (Smoke/Regression) and perform manual exploratory sessions.
* Exit Criteria: All planned tests executed; Allure reports generated.

2.6. Test Closure
* Goal: Finalize reports and conduct a retrospective.
* QA Action: Update Metrics (Pass Rate, DRE), archive test results, and identify "lessons learned."
---

## 3. The Testing Pyramid Strategy

To optimize the STLC, we apply the Test Pyramid model. This ensures that our lifecycle remains fast and cost-effective by focusing on the right types of tests at the right layers.

![alt](https://encrypted-tbn0.gstatic.com/licensed-image?q=tbn:ANd9GcS6UQz4Yce1dtYw6tUl7K5Khu3nUgcsJF5eCxPVvGJ70wURJSsh9NZonEnM0J-bE7NiBwbo-h4lRubrIUsOJyHq1fCl4ErD12B4rVoqZXnp4lZEm68)

* Unit (Base): High volume, high speed. Validates individual logic components.
* Integration/API (Middle): Validates business logic and data contracts without the overhead of a UI.
* E2E/UI (Top): Low volume, simulates the "End User" experience. Validates the most critical revenue paths.

## 4. Defect Management Lifecycle

When a failure occurs during the Execution phase, it enters the Defect Lifecycle. This process ensures that every bug is tracked from discovery to resolution.

1. New: Bug reported with logs and screenshots.
1. Assigned: Developer begins the root cause analysis.
1. Fixed: Code is repaired and deployed to the QA Environment.
1. Retest: QA verifies the fix specifically.
1. Verified/Closed: The fix is confirmed, and regression tests pass.

## 5. Integration with CI/CD

The STLC is fully automated within our GitHub Actions pipeline. This ensures that the lifecycle phases (Design -> Execution -> Reporting) happen every time a developer pushes code.

* Trigger: Pull Request is opened.
* Gate 1 (Static): Linting and Unit Tests.
* Gate 2 (Dynamic): Deployment to QA and execution of Smoke Suite.
* Gate 3 (Reporting): Allure report generation and "Go/No-Go" status update.

## 6. Traceability Matrix

To ensure 100% coverage, we maintain a logical link between requirements and tests:
* User Story ID $\rightarrow$ Acceptance Criteria $\rightarrow$ Manual Test Case $\rightarrow$ Automated Script ID.

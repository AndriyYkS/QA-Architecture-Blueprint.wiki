# Metrics & Test Health – SimpleShop

## 1. Philosophy: Data-Driven Quality

We believe in the principle: "You cannot improve what you cannot measure." However, we distinguish between Vanity Metrics (e.g., total number of test cases) and Actionable Metrics (e.g., defect leakage rate, execution time).

Our goal is to track metrics that indicate the reliability of our automation and the quality of the product under test.

---

## 2. Key Performance Indicators (KPIs)

These high-level metrics are reported to stakeholders (Management, Product Owners) to assess the overall project health.

### 2.1. Defect Removal Efficiency (DRE)
Measures how effective the QA team is at catching bugs before they reach production.

$$DRE = \frac{Bugs_{QA}}{Bugs_{QA} + Bugs_{Prod}} \times 100$$

* Target: > 95%
* Interpretation: If DRE drops below 90%, it means customers are finding too many bugs. Action: Review test coverage and "Shift-Left" processes.

### 2.2. Automation ROI (Return on Investment)
Estimates the time saved by running regression automatically versus manually.

$$TimeSaved = (Time_{Manual} \times Runs) - (Time_{Maintenance} + Time_{Dev})$$

* Goal: Positive trend.
* Action: If maintenance time exceeds execution savings, we pause new automation to refactor the framework.

---

## 3. Automation Health Metrics (Engineering)

These metrics monitor the technical stability of the test framework itself.

Metric | Definition | Threshold | Action if Failed
-- | -- | -- | --
Pass Rate | % of tests passing in the nightly run. | > 95% | Investigate environment stability or app regression immediately.
Flakiness Rate | % of tests that fail initially but pass on retry. | < 1% | Quarantine flaky tests. Do not allow them in the main pipeline.
Execution Time | Total time to run the full regression suite. | < 30 mins | Increase parallelization (add workers) or optimize wait strategies.
Code Coverage | % of application code executed by tests. | > 70% | Identify "dead zones" in the application logic.

---

## 4. Dealing with "Flakiness" (Test Reliability)

A "Flaky" test (one that produces indeterminate results) is the enemy of trust. We have a Zero Tolerance Policy for flakiness.

Our Protocol for Flaky Tests:
* Identification: Automated detection via Allure history (tests flipping status without code changes).
* Quarantine: The test is immediately moved to a @pytest.mark.flaky group and excluded from the CI Gate.
* Root Cause Analysis (RCA):
* *  Is it the Environment? (Slow network, 3rd party API down).
* *  Is it the Test? (Bad selector, poor wait condition).
* *  Is it the App? (Race condition in the UI).
* Fix or Delete: A quarantined test must be fixed within 1 sprint or permanently deleted.

## 5. Coverage Strategy

We track coverage from two perspectives to ensure we aren't just "testing code" but "testing requirements."

### 5.1. Requirements Traceability

We map tests to User Stories/Requirements.
* Metric: % of Acceptance Criteria covered by at least one test.
* Tooling: Use of Allure tags @allure.link("JIRA-123").
* Goal: 100% of Risk Level 1 & 2 requirements must be linked to automated tests.

### 5.2. Code Coverage (White Box)

While typically a developer metric, we monitor backend Code Coverage to find gaps in our API tests.
* Tooling: Coverage.py / JaCoCo.

## 6. Reporting & Visualization

We use Allure Reports as our central dashboard for transparency.
The Allure Dashboard provides:
* Overview: Total tests, passed, failed, broken, skipped.
* Trend: Historical graph showing stability over time (are we getting better or worse?).
* Categories: Grouping failures by type (e.g., AssertionError vs TimeoutError).
* * High TimeoutError $\rightarrow$ Usually indicates environment issues.
* * High AssertionError $\rightarrow$ Usually indicates a real bug.
* Timeline: Visualization of parallel execution efficiency.

## 7. Metric Review Cycle

Metrics are not just for display; they drive our process improvements.
* Weekly: Review Pass Rate and Flakiness in the team sync.
* Monthly: Review DRE and Execution Time trends.
* Quarterly: Review Automation ROI to decide on hiring or infrastructure budget.
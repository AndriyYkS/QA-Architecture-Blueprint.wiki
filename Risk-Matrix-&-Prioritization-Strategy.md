## 1. Philosophy: Why Risk-Based Testing?

In any software project, resources (time, budget, infrastructure) are finite, while potential test scenarios are infinite. We cannot test everything.

**Risk-Based Testing (RBT)** allows us to:
1. Prioritize testing efforts on features with the highest business impact.
1. Optimize the ROI of automation (automating what matters most).
1. Make informed "Go/No-Go" release decisions based on residual risk.

Core Formula: _Risk = Impact x Probability_

## 2. The Risk Matrix Model

We classify every feature or user story into one of four Risk Levels using the standard Probability-Impact Grid.


Impact / Probability | High Probability (New code, complex logic, history of bugs) | Medium Probability (Refactored code, average complexity) | Low Probability (Stable legacy code, simple UI changes)
-- | -- | -- | --
Critical Impact (Blocks revenue, data loss) | 🔴 R1 (Critical) | 🔴 R1 (Critical) | 🟠 R2 (High)
High Impact (Major feature broken, workaround exists) | 🔴 R1 (Critical) | 🟠 R2 (High) | 🟡 R3 (Medium)
Medium Impact (Minor functional issue, UX annoyance) | 🟠 R2 (High) | 🟡 R3 (Medium) | 🟢 R4 (Low)
Low Impact (Cosmetic, typo) | 🟡 R3 (Medium) | 🟢 R4 (Low) | 🟢 R4 (Low)

## 3. Risk Definitions

To remove subjectivity, we define "Impact" and "Probability" strictly within the context of SimpleShop.

3.1. Business Impact (Severity)
* Critical: Prevents the user from completing the core funnel (Login $\rightarrow$ Pay). Directly causes revenue loss or data corruption.
* High: Key functionality is broken, but a workaround exists. Significant UX degradation.
* Medium: Functionality works but creates friction or minor annoyance. Non-critical pages (e.g., FAQ).
* Low: Cosmetic issues, spelling errors, minor layout shifts.

3.2. Failure Probability (Likelihood)
* High: Feature involves new technology, complex algorithms, 3rd-party integrations (Payments), or has a history of regression.
* Medium: Standard CRUD operations, moderate complexity, familiar tech stack.
* Low: Static content, simple configuration changes, stable legacy components rarely touched.

## 4. Mitigation Strategy per Level

This section defines how we treat each risk level in our Test Plan.

Risk Level | Testing Strategy | Automation Priority | Release Gate
-- | -- | -- | --
🔴 R1 (Critical) | Thorough Testing. Positive, Negative, Boundary, Security, Performance. | Mandatory. Must be covered by E2E & Unit tests immediately. | Blocker. Cannot release with open R1 bugs.
🟠 R2 (High) | Strong Testing. Focus on happy paths and common edge cases. | High. Should be automated in the same sprint or next. | Conditional. Can release only with Product Owner approval and documented workarounds.
🟡 R3 (Medium) | Standard Testing. Verification of acceptance criteria. | Opportunistic. Automate if cheap/easy; otherwise Manual Regression. | Allowed. Release with known issues if documented.
🟢 R4 (Low) | Minimal/Ad-hoc. Sanity check or Exploratory testing only. | None. ROI is too low to maintain automation here. | Allowed. Release and fix in backlog.

## 5. SimpleShop Risk Assessment (Artifact)

Applying this methodology to our reference application, we have mapped the core modules as follows:


Feature / Module | Impact | Probability | Risk Level | Strategy / Coverage
-- | -- | -- | -- | --
Checkout & Payment | Critical | High | 🔴 R1 | 100% Automated (API Mocked + E2E). Run on every PR.
User Login / SSO | Critical | Medium | 🔴 R1 | Covered by Smoke Suite. Critical path.
Add to Cart | High | Medium | 🟠 R2 | Component/Integration tests.
Product Search | High | Medium | 🟠 R2 | API Testing for relevance; UI Smoke test.
User Profile/History | Medium | Low | 🟡 R3 | Manual Regression checklist.
Wishlist | Medium | Low | 🟡 R3 | Manual testing.
Footer / Static Pages | Low | Low | 🟢 R4 | Visual inspection only (if changed).


## 6. Dynamic Risk Adjustment

Risk is not static. It changes throughout the SDLC:

* Initial Assessment: Performed during Sprint Planning (Poker Planning).
* Re-evaluation: If a "Stable" module is refactored, its Probability jumps from Low to High, temporarily elevating it to R1/R2.
* Regression: We use this matrix to select a "Risk-Based Regression Pack" when time is limited (e.g., Hotfix release), executing only R1 and R2 tests.
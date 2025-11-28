# Test Strategy – SimpleShop

## 1. Purpose

This document defines the **overall test strategy** for SimpleShop and serves as a reusable template for other products.

It explains:

- what we test and why,
- how quality risks shape test coverage,
- how manual and automated testing work together,
- how testing integrates into SDLC & CI/CD.

---

## 2. Product Overview

SimpleShop is a fictional e-commerce application with:

- user authentication,
- product browsing,
- cart and checkout flow,
- order history and profile pages.

The domain is intentionally simple and familiar, so the strategy can be applied to real projects.

---

## 3. Testing Goals

The key testing goals:

- Ensure **reliable core flows** (login → product → cart → checkout).
- Detect issues **early** (shift-left).
- Use automation where it delivers the **most value**.
- Provide fast, actionable feedback through **CI/CD**.
- Maintain sustainable, measurable **test health**.

---

## 4. Test Levels

- **Unit tests** – owned by developers (not part of this repo).
- **Component/API tests**
- **UI tests**
- **End-to-end flow tests**
- **Manual exploratory testing**

---

## 5. Test Types

- **Functional**
  - smoke,
  - regression,
  - exploratory.
- **Non-functional** (lightweight in this blueprint)
  - performance indicators,
  - basic security checks.
- **Acceptance testing**
  - verifying release readiness.

---

## 6. Risk-Based Testing

Testing priorities come from the **Risk Matrix**:

- R1 – critical failure of login
- R3 – cart inconsistency
- R4 – checkout/order failures  
(Full table in *Risk Matrix* page)

Automation focuses on flows with:

- high business impact,
- high failure likelihood,
- stable architecture.

---

## 7. Manual Testing Approach

Manual testing includes:

- detailed test cases for high-risk flows,
- exploratory charters for complex or evolving features,
- a curated regression checklist.

Artefacts live in `/manual/`.

---

## 8. Automation Approach

Automation is implemented in C#/.NET and covers:

- core smoke flows,
- critical path regression (UI + API),
- API validation for stable backend behaviour.

Framework described in **Automation Architecture**.

---

## 9. Test Environment Strategy

- Dedicated `QA` environment for testing.
- Consistent test accounts.
- Mix of **static** and **generated** test data.

Automation config is environment-aware.

---

## 10. Success Metrics

Refer to **Metrics & Test Health** for definitions:

- automation coverage,
- flakiness rate,
- MTTR for tests,
- execution time trends,
- regression stability.

---

## 11. Traceability

Requirements → Risks → Manual tests → Automated tests are linked in **Traceability Matrix**.

---

## 12. Continuous Improvement

The Test Strategy is updated based on:

- risk changes,
- architecture changes,
- retrospective findings,
- metrics trends.

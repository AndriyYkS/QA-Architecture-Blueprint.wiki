# Test Architecture – SimpleShop

## 1. Purpose

This document describes the **test architecture** for SimpleShop:

- how manual + automated testing layers work together,
- how testing integrates with CI/CD,
- how responsibilities are separated across framework components.

It is designed as a **reference architecture** for modern web products.

---

## 2. High-Level QA Architecture

The architecture includes:

- manual test design,
- automated UI + API tests,
- structured C# automation framework,
- CI/CD pipelines,
- quality gates,
- metrics and reporting,
- STLC integrated into SDLC.

Diagram shown in **Architecture Diagrams**.

---

## 3. Manual Test Architecture

Manual artefacts are organised into:

- **test cases** (critical flows),
- **exploratory charters** (complex flows),
- **regression checklist**,
- **traceability matrix**.

Principles:
- lightweight but explicit,
- risk-driven depth,
- aligned with automation scope.

---

## 4. Automation Architecture (High-Level)

Automation consists of 4 logical modules:

- **Core**
  - configuration,
  - driver setup,
  - logging,
  - helpers.
- **API**
  - typed clients,
  - models,
  - helper utilities.
- **UI**
  - Page Object Model,
  - components,
  - controls abstraction.
- **Tests**
  - smoke,
  - regression,
  - UI/API separation,
  - tagging & categorisation.

Detailed description in **Automation Architecture** page.

---

## 5. Test Layers

- **API tests**
  - fast,
  - reliable,
  - business logic validation.
- **UI tests**
  - validate user journeys,
  - thin E2E layer.
- **Integration**
  - cross-module flows.

UI tests rely on API tests for backend consistency.

---

## 6. CI/CD Integration

Tests run through dedicated pipelines:

- PR smoke pipeline
- Nightly regression
- Release candidate pipeline

Tests are filtered via categories (“Smoke”, “Regression”, etc.).

Pipelines enforce **Quality Gates**.

---

## 7. Reporting & Observability

Automation uses:

- structured logs,
- screenshots & attachments,
- XML/Allure-style reports,
- metrics for:
  - flakiness,
  - execution time,
  - stability.

---

## 8. Extensibility

The architecture supports:

- new modules/features,
- new environments,
- replacing Selenium with Playwright,
- new test types (mobile, API contract, performance).

---

## 9. Relationship to Other Blueprint Pages

- Strategy → defines what and why
- Architecture → defines how  
- QA Process → defines workflow  
- Collaboration & Shift-Left → defines team structure  
- SDLC/STLC → defines lifecycle  
- Quality Gates → defines release criteria  
- Metrics → defines health indicators

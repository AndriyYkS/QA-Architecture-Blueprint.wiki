# Risk Matrix – SimpleShop

## 1. Purpose

The Risk Matrix identifies **product and quality risks**, classifies them, and maps them to testing activities.

It drives:

- test prioritisation,
- automation scope,
- regression planning.

---

## 2. Likelihood & Impact Model

Likelihood:
- Low (1)
- Medium (2)
- High (3)

Impact:
- Low (1)
- Medium (2)
- High (3)

Score = L × I (max 9).

---

## 3. Risk Register

| ID | Area | Description | L | I | Score | Mitigation |
|----|------|-------------|---|---|-------|------------|
| R1 | Auth | Login fails with valid credentials | 2 | 3 | 6 | UI+API smoke, regression |
| R3 | Cart | Items lost/duplicated in cart | 2 | 3 | 6 | UI cart tests, API cart tests |
| R4 | Checkout | Order not created | 2 | 3 | 6 | full checkout automation + exploratory |

(Full table stored in `/manual` and Strategy)

---

## 4. Risk → Test Mapping

Risks map to:

- manual test cases  
- automation suites  
- regression scope  

See **Traceability Matrix**.

---

## 5. Review Cycle

Matrix reviewed:

- per release,  
- after major feature changes,  
- when new risks appear.  

# Quality Gates – SimpleShop

## 1. Purpose

Quality gates define **objective criteria** that must be met before merging, deploying, or releasing.

They ensure that quality is **consistent and measurable**.

---

## 2. PR Quality Gates

A pull request cannot be merged unless:

- smoke tests pass  
- no critical defects open  
- review approved  
- code builds successfully  
- key risks covered  

---

## 3. QA Environment Gates

A build is accepted to QA only if:

- PR gates satisfied  
- sanity tests pass  
- no P0/P1 defects open  

---

## 4. Regression Quality Gates

Regression runs must meet:

- 95%+ pass rate  
- no critical regressions  
- flakiness below threshold  
- stable execution time  

---

## 5. Release Quality Gates

For a release candidate:

- all critical flows tested  
- all critical defects resolved  
- automation stable  
- metrics within safe range  

---

## 6. Adaptation

Gates should be tuned to:

- risk appetite  
- domain  
- regulatory requirements  

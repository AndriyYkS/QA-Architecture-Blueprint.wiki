# Test Lifecycle (STLC) – SimpleShop

## 1. Purpose

This page expands the **STLC** phases in detail and shows how they relate to SDLC & QA activities.

---

## 2. STLC Phases Overview

1. Test Planning  
2. Test Design  
3. Test Environment Setup  
4. Test Execution  
5. Defect Triage & Management  
6. Test Reporting & Closure  

Each phase maps directly to SDLC.

---

## 3. Detailed Breakdown

### 3.1 Planning
- risk assessment  
- scope definition  
- acceptance criteria review  
- automation feasibility  

Inputs:
- early business requirements  
Outputs:
- updated risks  
- draft tests  

---

### 3.2 Design
- manual test cases  
- exploratory charters  
- automation candidate marking  
- regression list  

Outputs:
/manual artifacts  

---

### 3.3 Environment Setup
- credentials  
- base URLs  
- test data  
- configuration  

Outputs:
- config stable for CI  

---

### 3.4 Execution
- manual + exploratory  
- automation suite  
- smoke/regression  
- CI/CD  

Outputs:
- defects  
- logs  
- reports  

---

### 3.5 Defect Lifecycle
- detect  
- log  
- triage  
- fix  
- verify  
- close  

Reuse across all defects.

---

### 3.6 Closure
- coverage verification  
- risk reassessment  
- metrics update  
- readiness report  

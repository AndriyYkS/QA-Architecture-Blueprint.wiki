# QA Process – SimpleShop

## 1. Purpose

This document explains **how QA integrates into SDLC and STLC**, how testing phases work, and how artefacts move across the development lifecycle.

It should be read with:

- Test Strategy,
- Collaboration & Shift-Left,
- Test Architecture,
- Risk Matrix,
- Quality Gates.

---

## 2. SDLC Overview

The SimpleShop process assumes an Agile SDLC:

1. Discovery  
2. Backlog Refinement  
3. Sprint Planning  
4. Design & Implementation  
5. Testing (manual + automation + CI)  
6. Release  
7. Retrospective & continuous improvement

QA participates from **stage 1** (shift-left).

---

## 3. STLC Phases

### 3.1 Test Planning
- Define risks  
- Define test approach  
- Define acceptance criteria quality  
- Identify automation candidates  

Outputs:
- Updated Risk Matrix  
- Update Strategy if needed

---

### 3.2 Test Design
- Write test cases  
- Create exploratory charters  
- Update traceability  
- Define regression scope  

Outputs:
- `/manual/*`

---

### 3.3 Test Environment Preparation
- Prepare QA env  
- Prepare test accounts  
- Prepare test data  

Outputs:
- config updates  
- environment readiness checklist  

---

### 3.4 Test Execution
- Manual execution  
- Exploratory sessions  
- Automated UI/API runs  
- CI pipelines  

Outputs:
- defects  
- execution reports  

---

### 3.5 Defect Management
- Logging  
- Triage with PO/Dev  
- Linking tests to defects  
- Prioritisation via risk  

Outputs:
- updated defect states  
- new automation candidates  

---

### 3.6 Test Closure
- coverage report  
- metrics summary  
- regression results  
- release readiness  

Outputs:
- contribution to Quality Gates  
- improvements for next sprint  

---

## 4. Collaboration Model

Outlined fully in **Collaboration & Shift-Left**, including:

- 3 Amigos,
- design reviews,
- bug triage,
- release GO/NO-GO.

---

## 5. Artefact Flow


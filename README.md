# Approximation Algorithms Seminar

Structured study of classical approximation algorithms for NP-hard optimization problems, with a focus on algorithmic design paradigms and provable performance guarantees.

This work reconstructs fundamental techniques from Chapter 35 of CLRS, including greedy methods, structural decomposition, and scaling-based approximation schemes, applied to representative problems such as Vertex Cover, Traveling Salesman Problem, Set Cover, and Subset Sum.

---

## Materials

- 📄 Report: [report/report.pdf](./report/report.pdf)  
- 📊 Slides: [slides/slides.pdf](./slides/slides.pdf)

---

## Overview

The seminar develops a unified perspective on approximation algorithms by analyzing how different techniques exploit structural properties of optimization problems to achieve bounded approximation ratios.

Covered problems:

- Vertex Cover — 2-approximation via greedy selection  
- Traveling Salesman Problem — 3/2-approximation via Christofides’ algorithm  
- Set Cover — logarithmic approximation via greedy strategy  
- Subset Sum — fully polynomial-time approximation scheme (FPTAS)  

---

## Key Insights

- Approximation algorithms rely on **structure exploitation** rather than exact optimization  
- Different problems admit distinct but recurring design paradigms:
  - greedy selection and local reasoning  
  - decomposition and combinatorial structure  
  - scaling and relaxation techniques  
- There is a fundamental trade-off between **solution quality** and **computational efficiency**

---

## Repository Structure

- `report/` — full written report with formal analysis  
- `slides/` — presentation slides designed for clear conceptual explanation  
- `src/` — LaTeX source files (essential components only)

---

## Context

Completed as part of the Algorithms & Data Structures curriculum at the Technical University of Munich (TUM).

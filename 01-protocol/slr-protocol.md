# Systematic Literature Review Protocol
### Understanding Architectural Conformance in Distributed Systems: A Systematic Review

---

## 1. Introduction

This document presents the protocol followed to conduct the Systematic Literature Review (SLR) on **Architectural Conformance Checking (ACC)** in distributed systems with asynchronous communication.  
The protocol ensures transparency, repeatability, and reduces the probability of researcher bias, following the guidelines proposed by **Kitchenham (2007)** and **Wohlin’s snowballing methodology (2014)**.

---

## 2. Objective of the Study

The main objective of this SLR is to identify:

- How architectural conformance checking is performed in distributed systems.
- How the *planned architecture* is defined and represented.
- How the *implemented architecture* is recovered.
- Which processes, technologies, and techniques are used for ACC.
- How architectural violations are detected.
- What challenges are reported by the literature.

The review covers distributed systems including **microservices**, **event-driven architectures**, and other asynchronous, loosely coupled systems.

---

## 3. Research Questions (RQs)

### **RQ1. How is the planned architecture addressed in distributed systems?**

### **RQ2. How is the implemented architecture identified and represented?**

### **RQ3. How is the architectural conformance checking process performed?**

---

## 4. Search Strategy

### 4.1 Databases

Searches were conducted in the following digital libraries:

- **ACM Digital Library**
- **IEEE Xplore**
- **Scopus**
- **ScienceDirect**
- **Web of Science**

### 4.2 Search String

The search string was constructed to include synonyms for distributed systems, asynchronous communication, and architectural conformance checking.  
The exact strings used for each database are provided in:

➡️ [Search String](./search-string.md)

### 4.3 Search Execution

The search was executed in **March 2025** using the native search engines of each database.

---

## 5. Study Selection Process

The selection process follows **Kitchenham’s guidelines**.

### 5.1 Inclusion Criteria (IC)

- **IC1:** Papers explicitly addressing Architectural Conformance Checking (ACC).  
- **IC2:** Papers discussing phases or elements of ACC, when ACC is a core focus.  
- **IC3:** Papers presenting methods, techniques, tools, case studies, or empirical evaluations related to ACC.

### 5.2 Exclusion Criteria (EC)

- **EC1:** Conference proceedings volumes.  
- **EC2:** White papers, short papers, or position papers.  
- **EC3:** Papers not written in English.  
- **EC4:** Secondary studies (SLRs, MLRs, surveys).  
- **EC5:** Papers not addressing ACC.  
- **EC6:** Papers not addressing ACC in distributed systems.  
- **EC7:** Papers misaligned with the research questions.  
- **EC8:** Papers without full-text availability.  
- **EC9:** Theses, dissertations, or monographs.

### 5.3 Selection Stages

The selection process was carried out in **three stages**:

1. **Stage 1 — Obtaining the initial set of studies**  
   Automatic search in databases → 576 retrieved papers.

2. **Stage 2 — Study Selection**  
   - Duplicate removal  
   - Metadata screening (title, abstract, keywords)  
   - Full-text reading  
   → 12 primary studies selected.

3. **Stage 3 — Snowballing** (Backward + Forward)  
   Conducted in **April 2025** following **Wohlin (2014)**.  
   → 487 studies retrieved, 5 accepted.  

**Final set: 17 primary studies.**


---

## 6. Quality Assessment

Given the small number of final studies (17) and the strong alignment with the research scope after full-text reading, no additional quality checklist was applied.  
This follows Kitchenham’s recommendation allowing tailored assessment depending on study characteristics.

---

## 7. Data Extraction

Data were extracted using a structured form containing:

- **A1–A6:** Metadata and study characterization  
- **A7:** Type of distributed system  
- **A8–A11:** Representation and definition of planned architecture (RQ1)  
- **A12–A13:** Recovery and representation of implemented architecture (RQ2)  
- **A14–A15:** ACC process execution details (RQ3)  
- **A16:** Architectural violations (RQ3)  
- **A17:** Challenges (RQ3)

Templates and filled forms are available in:

➡️ [Data Extraction](./../05-data-extraction/)

---


## 8. References

- B. Kitchenham et al., Guidelines for performing systematic literature reviews in software engineering., 2007.
- C. Wohlin, Guidelines for snowballing in systematic literature studies and a replication in software engineering. In Proceedings of the 18th international conference on evaluation and assessment in software engineering, 2014, pp. 1–10.  

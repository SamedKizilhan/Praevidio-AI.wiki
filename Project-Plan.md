# Project Plan: Praevidio AI (Spring 2026)

This document outlines the strategic roadmap, technical milestones, and development phases for **Praevidio AI** during the Spring 2026 semester. The primary objective for this term is to develop and validate a risk analysis model specifically focused on **Lung Cancer**.

---

## 1. Project Objectives

* **Data Engineering:** Preprocessing and normalizing lung cancer datasets (e.g., Kaggle) to align with clinical standards.
* **NLP Integration:** Implementing speech-to-text systems (Whisper) to capture patient symptoms in natural language.
* **Knowledge Retrieval (RAG):** Building a Retrieval-Augmented Generation architecture to map verbal symptoms to **ICD-10** and **ICD-O-3** codes.
* **Probabilistic Modeling:** Developing a risk scoring engine using **Bayesian Belief Networks (BBN)** to handle clinical uncertainty.
* **Model Validation:** Evaluating the model's accuracy and reliability based on established oncological benchmarks.

---

## 2. Key Milestones

| Milestone | Date | Description |
| :--- | :--- | :--- |
| **Project Kickoff** | 3 March 2026 | Wiki setup and initial research phase. |
| **Midterm Report** | 31 March 2026 | Submission of technical progress and preliminary model architecture. |
| **Final Delivery** | 11 June 2026 | Poster presentation and submission of the final validation report. |

---

## 3. Development Schedule

### Phase 1: Infrastructure & Data Normalization (March 3 – March 22)
* **Week 1:** Setup GitHub repository (Issues, Milestones, Wiki). Source and clean the Lung Cancer dataset; normalize categorical variables.
* **Week 2:** Implement OpenAI Whisper for Turkish medical terminology preprocessing.
* **Week 3:** Setup vector database (Supabase/pgvector) and index ICD-10 symptom-code hierarchies.

### Phase 2: Midterm Finalization & Core Logic (March 23 – March 30)
* **Week 4:** Develop the RAG mechanism for symptom-to-code mapping. Prepare the **Midterm Report** detailing the system architecture.

### Phase 3: Advanced Modeling - Bayesian Belief Networks (April 1 – May 10)
* **Modeling Strategy:** Implement a **Bayesian Belief Network (BBN)** to represent causal relationships between risk factors (e.g., Smoking - F17) and symptoms (e.g., Cough - R05).
* **Probability Mapping:** Use the cleaned dataset to populate **Conditional Probability Tables (CPT)** for incomplete data handling.
* **Clinical Integration:** Integrate T.C. Ministry of Health screening guidelines into the probabilistic nodes.

### Phase 4: Validation & Optimization (May 11 – May 31)
* **Testing:** Run performance benchmarks (Accuracy, F1-Score) using hold-out test data and clinical scenarios.
* **Refinement:** Optimize the "Doctor-Ready" report generation logic to meet clinical standards.

### Phase 5: Finalization & Presentation (June 1 – June 11)
* **Documentation:** Finalize the project Wiki, README, and technical reports.
* **Presentation:** Prepare the poster and live demo for the final session on **June 11**.

---

## 4. Technical Stack & Standards

* **Project Management:** GitHub (Issues, Milestones, Wiki).
* **AI/ML Libraries:** Python, `pgmpy` or `pomegranate` (for BBN), LangChain (for RAG).
* **Speech Processing:** OpenAI Whisper.
* **Database:** Supabase (PostgreSQL + pgvector).
* **Clinical Standards:** ICD-10 (Diagnosis codes), ICD-O-3 (Oncology standards), KETEM Screening Protocols.
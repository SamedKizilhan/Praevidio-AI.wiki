<html><head></head><body><h1>Project Plan: Praevidio AI (Spring 2026)</h1>
<p>This document outlines the strategic roadmap, technical milestones, and development phases for <strong>Praevidio AI</strong> during the Spring 2026 semester. The primary objective for this term is to develop and validate a risk analysis model specifically focused on <strong>Lung Cancer</strong>.</p>
<blockquote>
<p><em>Note: This plan has been updated to reflect the choices actually realized during the term — most notably the move from the initial Kaggle dataset to real NLST data + literature, a local ChromaDB vector store (instead of Supabase/pgvector), direct ChromaDB usage for RAG (LangChain was not used), and calibration/clinical-utility evaluation (instead of accuracy/F1).</em></p>
</blockquote>
<hr>
<h2>1. Project Objectives</h2>
<ul>
<li><strong>Data Engineering:</strong> Source and normalize real clinical data. The initial Kaggle dataset proved synthetic and was replaced by the <strong>NLST clinical trial</strong> ($n=53{,}452$) for risk-factor probabilities and <strong>peer-reviewed literature</strong> for symptom probabilities.</li>
<li><strong>NLP Integration:</strong> Implement a cascade voice pipeline — <strong>Whisper</strong> (Speech-to-Text), <strong>GPT-4o-mini</strong> (structured slot extraction), and <strong>OpenAI TTS</strong> (spoken summary) — to capture symptoms in natural language.</li>
<li><strong>Knowledge Retrieval (RAG):</strong> Build a Retrieval-Augmented Generation component (ChromaDB) to map verbal symptoms to <strong>ICD-10</strong> codes (with <strong>ICD-O-3</strong> as an oncology reference standard).</li>
<li><strong>Probabilistic Modeling:</strong> Develop an explainable risk-scoring engine using a <strong>hybrid Bayesian Belief Network (BBN)</strong> — NLST-learned risk-factor CPTs plus literature-elicited symptom CPTs — extended with three additional risk factors (family history, occupational/asbestos exposure, provincial air pollution) and pack-year-aware smoking.</li>
<li><strong>Screening Awareness:</strong> Add a symptom-independent <strong>LDCT screening-eligibility</strong> flag (USPSTF criteria) so high-risk asymptomatic individuals are still directed to screening.</li>
<li><strong>Model Validation:</strong> Evaluate the model with <strong>risk-appropriate metrics</strong> — calibration (Brier, ECE, reliability curve), discrimination (AUC-ROC, AUPRC), and <strong>Decision Curve Analysis</strong> — on held-out NLST data, plus a prepared expert-validation protocol.</li>
</ul>
<hr>
<h2>2. Key Milestones</h2>

Milestone | Date | Description
-- | -- | --
Project Kickoff | 3 March 2026 | Wiki setup and initial research phase.
Midterm Report | 31 March 2026 | Submission of technical progress and preliminary model architecture.
Final Delivery | 11 June 2026 | Poster presentation and submission of the final validation report.


<hr>
<h2>3. Development Schedule</h2>
<h3>Phase 1: Infrastructure &amp; Data Normalization (March 3 – March 22)</h3>
<ul>
<li><strong>Week 1:</strong> Setup GitHub repository (Issues, Milestones, Wiki). Source and clean the lung cancer dataset; normalize categorical variables.</li>
<li><strong>Week 2:</strong> Implement OpenAI Whisper for Turkish medical terminology preprocessing.</li>
<li><strong>Week 3:</strong> Setup a local vector database (<strong>ChromaDB</strong>) and index the ICD-10 symptom-code knowledge base.</li>
</ul>
<h3>Phase 2: Midterm Finalization &amp; Core Logic (March 23 – March 30)</h3>
<ul>
<li><strong>Week 4:</strong> Develop the RAG mechanism for symptom-to-code mapping. Prepare the <strong>Midterm Report</strong> detailing the system architecture.</li>
</ul>
<h3>Phase 3: Advanced Modeling — Hybrid Bayesian Belief Network (April 1 – May 10)</h3>
<ul>
<li><strong>Modeling Strategy:</strong> Implement a <strong>hybrid BBN</strong> representing risk factors (e.g., Smoking — F17) → Cancer → symptoms (e.g., Cough — R05).</li>
<li><strong>Probability Mapping:</strong> Learn risk-factor CPTs from <strong>NLST data</strong> and elicit symptom CPTs from <strong>peer-reviewed literature</strong>; integrate the three additional risk factors via <strong>odds-ratio adjustment</strong> and refine smoking with <strong>pack-years</strong>.</li>
<li><strong>Calibration:</strong> Correct the smoking "explaining-away" pathology via sensitivity analysis; validate new-factor odds ratios.</li>
</ul>
<h3>Phase 4: Validation, New Factors &amp; Conversational Agent (May 11 – May 31)</h3>
<ul>
<li><strong>Evaluation:</strong> Run <strong>risk-appropriate benchmarks</strong> — calibration (Brier, ECE, reliability), discrimination (AUC-ROC, AUPRC), and <strong>Decision Curve Analysis</strong> — on hold-out data and clinical scenarios. <em>(Accuracy/F1 were dropped as inappropriate for a calibrated risk tool.)</em></li>
<li><strong>Conversational Agent:</strong> Build the cascade voice agent (STT → LLM → TTS) and the screening-eligibility flag.</li>
<li><strong>Refinement:</strong> Optimize the "Doctor-Ready" report (new factors, per-factor risk drivers, screening banner) to meet clinical standards.</li>
</ul>
<h3>Phase 5: Finalization &amp; Presentation (June 1 – June 11)</h3>
<ul>
<li><strong>Explainability &amp; Documentation:</strong> Add Shapley / context-dependence explainability; finalize the project Wiki, README, glossary, and technical reports.</li>
<li><strong>Presentation:</strong> Prepare the poster and live demo for the final session on <strong>June 11</strong>.</li>
</ul>
<hr>
<h2>4. Technical Stack &amp; Standards</h2>
<ul>
<li><strong>Project Management:</strong> GitHub (Issues, Milestones, Wiki).</li>
<li><strong>AI/ML Libraries:</strong> Python 3.12, <code>pgmpy</code> (BBN), <code>scikit-learn</code> (evaluation). RAG is implemented directly with the <strong>ChromaDB</strong> client (LangChain was not used).</li>
<li><strong>Speech &amp; Language:</strong> OpenAI <strong>Whisper</strong> (STT), <strong>GPT-4o-mini</strong> (slot extraction), <strong>OpenAI TTS</strong> (spoken summary).</li>
<li><strong>Vector Store:</strong> <strong>ChromaDB</strong> (local, persistent) for ICD-10 retrieval.</li>
<li><strong>Reporting:</strong> Jinja2 + WeasyPrint (bilingual PDF).</li>
<li><strong>Clinical Standards:</strong> ICD-10 (diagnosis codes), ICD-O-3 (oncology reference), KETEM screening protocols, and USPSTF/NLST LDCT screening criteria.</li>
</ul></body></html>
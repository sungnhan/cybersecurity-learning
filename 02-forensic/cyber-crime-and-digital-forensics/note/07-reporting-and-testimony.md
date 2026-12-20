# 07 — Evidential Reporting & Expert Witness Testimony

> **Week 7** | **Goal:** Write a clear, reproducible, legally defensible evidential report (critical for the 50% coursework) and prepare to defend findings under cross-examination.

---

## Key Topics to Cover

- Standard structure of an **Evidential Forensic Report**
- Writing an **Executive Summary** for a non-technical audience (judges, juries, legal counsel)
- Documenting methodology (tools, exact versions, configuration, commands, verification hashes)
- Exhibit referencing (consistent exhibit IDs linked directly to Chain of Custody)
- Clearly separating **Factual Findings** (observable facts) from **Interpretation / Expert Opinion**
- Explicitly stating **Limitations & Alternative Hypotheses** (what the evidence *cannot* prove)
- Preparing for **Cross-Examination** (remaining impartial, never speculating beyond the evidence)
- Communicating technical evidence clearly without unexplained jargon

---

## 1. Evidential Report Blueprint (Coursework Structure)

*(Annotate each section with its purpose and common pitfalls to avoid.)*

1. **Title Page & Case Metadata** (Case ID, Investigator, Date, Version)
2. **Executive Summary** *(concise, plain-English overview for non-technical readers)*
3. **Instructions / Scope & Objectives** *(what questions were you instructed to answer?)*
4. **Exhibit Summary & Integrity Verification** *(exhibit references, descriptions, pre-/post-hashes)*
5. **Tools & Methodology** *(tool names, versions, justification for selection, reproducible workflow)*
6. **Factual Findings & Timeline** *(verifiable facts only, exhibit refs, explicit timestamps + timezone)*
7. **Analysis & Expert Interpretation** *(correlating multiple artefacts to address the scope)*
8. **Limitations & Alternative Explanations** *(assumptions, data gaps, competing hypotheses)*
9. **Conclusions** *(directly answer the scope without overstating certainty)*
10. **Appendices** *(contemporaneous notes, hash tables, detailed logs, glossary)*

---

## 2. Evidential Language (Avoid vs. Prefer)

| Avoid (Speculative / Overstated) | Prefer (Factual / Court-Defensible) |
|---|---|
| *"Suspect X definitely downloaded and opened the confidential file at 14:00."* | *"Account `UserA` has a Chrome download entry for `secret.pdf` (SHA-256: `...`) at `14:00:12 UTC`, corroborated by an LNK file created at `14:00:45 UTC`. These artefacts indicate activity under account `UserA`, but alone do not identify the physical individual at the keyboard."* |
| *(Add 2 more examples from your own coursework/lab practice)* | |

---

## 3. Hands-On Practice (Implement & Analyse)

- **Week 7 Capstone Exercise:** Take one complete lab investigation (from Weeks 3–6) and draft a full **Mock Evidential Report** following the 10-part blueprint above. Then play opposing counsel and write 5 probing cross-examination questions targeting your methodology and limitations.
- **Mock Report Link:** *(e.g. `labs/lab-07-mock-report.md`)*

---

## 4. Common Cross-Examination Traps

- Being pressured into a binary "Yes/No" answer on a nuanced technical question.
- Questions outside your expertise or outside the examined exhibits (correct response: *"That is outside my area of expertise / outside the scope of data I examined"*).
- Challenges to tool reliability (mitigation: cross-verify critical artefacts using a second independent tool or manual hex inspection).

---

## 5. Self-Check Questions (Active Recall)

1. Why does proactively disclosing **limitations** in a forensic report *strengthen* an expert witness's credibility rather than weaken it?
2. If two forensic tools (e.g., Autopsy and Eric Zimmerman's Tools) display timestamps differing by 1 hour, how should you investigate and document the discrepancy?
3. Where is the boundary between explaining the technical meaning of an artefact and concluding that a defendant is guilty?

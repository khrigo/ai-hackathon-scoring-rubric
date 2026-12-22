# Six-Criterion Scoring Rubric for AI Hackathon Projects

Companion rubric to *"Designing Scoring Rubrics for Judging AI Hackathon Projects: A Practitioner's Position Paper"* (DOI: [10.2139/ssrn.7811338](https://doi.org/10.2139/ssrn.7811338)).

## Five Design Principles

- **P1. Few, weighted criteria aligned with the event's purpose.** Use 4–6 explicitly weighted criteria aligned with what the event rewards; merge overlapping criteria and replace unobservable criteria with concrete evidence requirements.
- **P2. Anchored levels, coarse scales.** Use a 5-point scale with observable behavioral anchors at 1, 3, and 5 (levels 2 and 4 are used between anchors).
- **P3. AI-specific evidence requirements.** Request explicit submission evidence for output-quality evaluation, model failure/unavailability handling, external data flows, and live vs. scripted demo status.
- **P4. Process safeguards against noise.** Assign at least three judges per project, calibrate on 2–3 reference submissions, standardize per-judge scores before aggregation, review large disagreements, and report intraclass correlation (ICC).
- **P5. Feedback tied to criteria.** Require 1–2 sentences of evidence-based justification per criterion.

## Scoring Rubric (1–5 Scale)

Levels **2** and **4** are used for work between adjacent anchors. Missing required evidence is scored at the lower anchor. Presentation quality is intentionally omitted as a separate criterion to avoid rewarding polish over substance.

| # | Criterion (Weight) | 1 — Weak | 3 — Adequate | 5 — Strong |
|---|---|---|---|---|
| 1 | **Problem and user value (20%)** | Problem unclear or generic; no identifiable user | Plausible problem and user; value asserted | Specific user and problem; evidence of need (e.g., user conversations, data) |
| 2 | **Working system (20%)** | Demo is mock-ups or scripted; core flow does not run | Core flow works in a controlled demo | Judges can run it or see it run live on new input; setup is documented |
| 3 | **AI engineering and evaluation (20%)** | Single prompt to a model API; no evidence of output quality | Some prompt or retrieval design; informal examples | Systematic design (retrieval, tools, constraints) and a small, reported evaluation of output quality |
| 4 | **Reliability, safety and data handling (15%)** | No handling of wrong or unavailable model output; data flows unclear | Basic error handling; data flows described | Graceful handling of model errors; clear data minimization; risks named with mitigations |
| 5 | **Technical quality (15%)** | Code hard to follow; no structure | Reasonable structure and readability | Clean, idiomatic, tested where it matters |
| 6 | **Originality (10%)** | Re-implementation of a common demo | New combination or application | Genuinely new approach or insight |

### Required Submission Template Fields

- **For Criterion 3:** A short description of how output quality was checked and the reported results.
- **For Criterion 4:** A list of external services that receive user data, plus how model errors or unavailability are handled.
- **For Criterion 2:** Disclosure of whether the demo is live, recorded, or scripted, with reproducible setup instructions.

## Aggregation Procedure

1. **Assignment:** Assign each project to at least three judges, balancing apparent quality and avoiding conflicts of interest.
2. **Calibration:** All judges score the same 2–3 reference submissions and compare interpretations against the anchors before scoring their batch.
3. **Independent scoring:** Judges score every criterion independently and write 1–2 sentences of justification per criterion.
4. **Weighted score per judge:** Compute $s(i,j) = \sum_k w_k \cdot \text{score}(i,j,k)$.
5. **Normalization:** For each judge $j$ with batch mean $m(j)$ and standard deviation $d(j)$, compute $z(i,j) = (s(i,j) - m(j)) / d(j)$. For very small batches, report both raw and normalized rankings.
6. **Aggregation:** A project's final score is the mean of its standardized scores across judges.
7. **Disagreement check:** Projects with a wide spread of standardized scores receive an additional review before finalizing results.
8. **Reporting:** Compute and publish an agreement statistic such as intraclass correlation (ICC).

## One-Page Judge Guidance

- Score the evidence in front of you, not the potential of the idea.
- Use the anchors; use 2 or 4 when a project falls between anchors.
- Score all criteria for one project before moving on, writing justifications immediately.
- Re-read the anchors after every five projects to counter drift.
- Do not reward technologies by name: using a large model is not evidence of engineering quality.
- Distinguish live demos from recorded or scripted ones, and state which you saw.
- Declare any conflict of interest and skip the project.
- Keep feedback specific, respectful, and tied to the criteria.

## Hypothetical Worked Example

Public-transport rules assistant (Section 5.2 of the paper):

| Criterion | Weight | Score | Weighted Contribution |
|---|---:|---:|---:|
| Problem and user value | 0.20 | 3 | 0.60 |
| Working system | 0.20 | 5 | 1.00 |
| AI engineering and evaluation | 0.20 | 4 | 0.80 |
| Reliability, safety and data handling | 0.15 | 3 | 0.45 |
| Technical quality | 0.15 | 3 | 0.45 |
| Originality | 0.10 | 2 | 0.20 |
| **Total** | **1.00** | — | **3.50** |

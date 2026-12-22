# AI Hackathon Scoring Rubric

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25538550.svg)](https://doi.org/10.5281/zenodo.25538550)

A practitioner-oriented, behaviorally anchored scoring rubric and judging protocol for evaluating AI hackathon submissions. This repository is the open-source companion artifact to *"Designing Scoring Rubrics for Judging AI Hackathon Projects: A Practitioner's Position Paper"* (DOI: [10.2139/ssrn.7811338](https://doi.org/10.2139/ssrn.7811338)).

## What Is Included

- `rubric.md` — Human-readable 6-criterion rubric (1–5 scale with behavioral anchors at 1, 3, and 5), five design principles (P1–P5), aggregation procedure (including z-score normalization and ICC reporting), judge guidance, and a worked example.
- `rubric.json` — Machine-readable JSON schema of the criteria, weights, anchors, submission evidence requirements, aggregation steps, and event-type adaptations for direct import into hackathon judging platforms or spreadsheets.
- `CITATION.cff` — Citation File Format (CFF 1.2.0) metadata for GitHub and Zenodo archiving.
- `LICENSE` — MIT License.

## Adapting the Rubric

Organizers should publish criterion weights and anchors before the event and adapt weights to their format:

- **Engineering-craft events:** Weight the event's core technical constraint heavily; merge AI-specific criteria when AI components are optional.
- **Production-oriented AI events:** Place the highest weight on *AI engineering and evaluation* and *Reliability, safety and data handling*, and require live runs on new input.
- **Learning-oriented events:** Weight *Problem and user value* and *Originality* more strongly, publish a worked example in advance, and make criterion-tied written feedback the primary deliverable.

Note on LLM-assisted judging: per Section 6 of the paper, LLM tools should be limited to administrative tasks (checking required evidence fields or summarizing repositories); every score should be assigned by a human judge applying the rubric.

## How to Cite

If you use or adapt this rubric in a competition, course, or publication, please cite the accompanying paper:

### APA

Khrypchenko, I. (2026). *Designing scoring rubrics for judging AI hackathon projects: A practitioner's position paper*. SSRN Electronic Journal. https://doi.org/10.2139/ssrn.7811338

### BibTeX

```bibtex
@article{khrypchenko2026rubrics,
  author  = {Khrypchenko, Ihor},
  title   = {Designing Scoring Rubrics for Judging AI Hackathon Projects: A Practitioner's Position Paper},
  journal = {SSRN Electronic Journal},
  year    = {2026},
  doi     = {10.2139/ssrn.7811338},
  url     = {https://papers.ssrn.com/sol3/papers.cfm?abstract_id=7811338}
}
```

## License

Released under the [MIT License](LICENSE).

# Changelog / 研发日志

This log records verified project milestones. Dates refer to the work described, not public software release tags. The complete application source is not distributed in this repository.

## 2026-12-27 — Tutor hint quality / 导师提示质量

- The team project remains at checkpoint 2, awaiting review.
- An independent local source candidate added conservative guardrails against five types of model-assisted hint problems: spelled-out final numbers, explicit direction or option disclosure, answer-leading questions and subject mismatch.
- Added 13 regression tests. All 46 local unit tests passed (33 existing + 13 new). This does not establish full integration, live-model quality or educational efficacy.
- The candidate preserves the earlier running project. Full build, mock browser integration and authorized live-model validation remain separate next steps.

## 2026-12-26 — Public documentation

- Published the [CRP design and public evidence](docs/CRP_DESIGN.md).
- Updated the project description to emphasize the learner's difficulty transferring an AI explanation to a new problem.
- Clearly separated the functional demo from real learner experiments.

## 2026-12-24 — First classroom prototype and candidate improvements

- Recorded a [59-second functional demo](https://github.com/ZYXStudio/ThinkBridge/releases/tag/cp2-functional-demo-2026-12-24) in visitor mode; associated checks: 23 unit tests and 2 browser tests.
- Submitted the demo to checkpoint 2. The first checkpoint had passed.
- Later local candidate: 34 independent assessment questions, press-to-talk mentor interaction, 33 unit and 29 browser tests passed, including 6 simulated voice tests.

## Pending validation

- Real model diagnosis and guided practice; real microphone; image recognition and synchronization.
- Full 2–3 minute functional demonstration.
- Voluntary, appropriately approved evaluation of independent problem solving and delayed transfer with genuine evidence.

For the scope of evidence and how to review it, see the [public validation guide](docs/VALIDATION_GUIDE.md).

# Labs for mod-101-evaluation-foundations (Evaluation Foundations: Validity, Estimation, and the Math of Measurement)

Guided, step-by-step hands-on sessions with supplied data, concrete expected outputs, and short checkpoints. Labs are narrower than the open-ended `exercises/` in this module — they walk you through one computation on one dataset, so you can feel each chapter's tool in your hands before you try to apply it at scale.

Take the labs in order; later labs assume the setup from earlier ones.

- [`lab-01-wilson-vs-wald-in-practice.md`](lab-01-wilson-vs-wald-in-practice.md) — compute Wilson and Wald 95% intervals on three eval-shaped data points by hand and verify against `statsmodels`; see the Wald collapse at the boundary directly. Covers chapter 03. ~45 minutes.
- [`lab-02-paired-bootstrap-and-mcnemar-on-a-toy-eval.md`](lab-02-paired-bootstrap-and-mcnemar-on-a-toy-eval.md) — run McNemar (exact) by hand, implement a 10-line paired bootstrap, and observe the "marginal-CI overlap is not a paired test" phenomenon on a supplied 50-item comparison. Covers chapters 04–05. ~60 minutes.
- [`lab-03-bh-correction-and-the-four-question-protocol.md`](lab-03-bh-correction-and-the-four-question-protocol.md) — apply Benjamini–Hochberg to a 15-slice p-value table, compare against Bonferroni, then work the chapter-07 four-question protocol against a short fictional model-card excerpt. Covers chapters 06–07. ~60 minutes.

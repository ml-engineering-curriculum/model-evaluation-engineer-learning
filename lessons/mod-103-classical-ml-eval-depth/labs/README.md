# Labs for mod-103-classical-ml-eval-depth (Classical ML Evaluation Depth: Calibration, Slicing, and Fairness)

Guided, calculator-level sessions that complement the chapters. Each lab is a tight computation on a small, inspectable dataset — the point is to feel one mechanism directly before the exercises stretch the same mechanics across a realistic dataset.

- [`lab-01-ece-and-reliability-by-hand.md`](lab-01-ece-and-reliability-by-hand.md) — 45 min. Chapter 02. Compute per-bin reliability-diagram points, ECE, and MCE by hand on 10 items under both fixed-width and quantile binning, and reproduce with `sklearn.calibration.calibration_curve`.
- [`lab-02-operating-point-three-framings.md`](lab-02-operating-point-three-framings.md) — 60 min. Chapter 04. Enumerate every confusion matrix on a 10-item classifier, pick an operating point three ways (expected utility, Neyman–Pearson, fixed budget), and run a sensitivity sweep on the cost ratio.
- [`lab-03-impossibility-on-two-groups.md`](lab-03-impossibility-on-two-groups.md) — 60 min. Chapters 05–06. Compute demographic parity, equalized odds, equal opportunity, and predictive parity by hand on a 20-item two-group classifier with divergent base rates at three thresholds, and watch the Chouldechova trade-off move.

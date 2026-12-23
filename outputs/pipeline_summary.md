# Pipeline run summary

## Data audit

- Validation: **passed**
- Catalogue rows: **83**
- Roeder subset: **82**
- Survey fields: **6**

## Main diagnostics

- 1D GMM BIC winner: **K=6** (BIC 440.10).
- Runner-up: **K=3**, only **2.12 BIC points** behind. This is a modest advantage, not decisive evidence for a unique model order.
- Across measurement-error simulations, model-order frequencies were **K=3: 36%, K=5: 12%, K=6: 50%, K=7: 2%**. K=6 won **50.0%** of runs; these are empirical sensitivity results, not posterior probabilities.
- The selected K=6 solution contains **3 components below 5% weight**, with approximate support counts [3.0, 2.0, 2.0].
- Sky-only HDBSCAN AMI with survey-field labels ranged from **0.796** to **0.911**.
- Covariance-floor sweep: **1 km/s -> K=6, 10 km/s -> K=6, 25 km/s -> K=6, 40 km/s -> K=3, 50 km/s -> K=3, 80 km/s -> K=3, 100 km/s -> K=3**. This is a numerical sensitivity test, not an error-aware likelihood.
- Catalogue provenance variants: **Known_typo_82: K=3 (n=82); Postman_83: K=7 (n=83); Roeder_82: K=6 (n=82)**.
- Mean membership ARI versus baseline across perturbations: **K=3: 1.000; K=6: 0.985**.
- The 3D redshift-space GMM BIC winner was **K=6**; it is an exploratory representation and not independent confirmation.

## Interpretation

The measurement-error frequencies use 50 perturbed catalogues and 30 EM initialisations per candidate model in each draw, using the same 30-start budget as the baseline. They are conditional on this simulation and optimisation setup, not posterior probabilities.

This pipeline assesses the stability of candidate statistical groupings. It does **not** certify galaxy-cluster membership or establish that mixture components are gravitationally bound systems. Strong alignment with survey-field labels in the sky-only control is a warning that clustering can recover observational design. The 3D analysis uses approximate redshift-space coordinates and is not an independent validation of the 1D velocity analysis.

## Files

See the accompanying CSV tables, plots, and `run_manifest.json` for the detailed results and execution metadata.

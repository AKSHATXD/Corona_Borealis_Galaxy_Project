# Galaxy Population Discovery — Corona Borealis

A reproducible unsupervised-learning study of candidate galaxy populations in the Corona Borealis survey. The project focuses on **when clustering results are useful and when they are fragile**, rather than claiming that statistical components are confirmed physical galaxy groups.

## Project files

- `Galaxy_Population_Reliability.ipynb` — the complete analysis pipeline, from catalogue validation to model diagnostics and explorer generation.
- `Galaxy_Explorer.html` — a self-contained interactive explorer; open it directly in a browser.
- `report.pdf` — five-page academic report, typeset in LaTeX to match the supplied sample format.
- `report.tex`, `report_assets/` — editable report source and its figures.
- `data/` — the 83-object input catalogue.
- `outputs/` — generated CSV diagnostics, figures, summary and run manifest.
- `requirements.txt` — Python dependencies.

## Run the project

Python 3.10 or later is recommended.

```bash
python -m venv .venv
# macOS / Linux
source .venv/bin/activate
# Windows PowerShell
# .venv\Scripts\Activate.ps1

pip install -r requirements.txt
jupyter lab
```

Open `Galaxy_Population_Reliability.ipynb` and run all cells from top to bottom. The notebook writes the analysis outputs to `outputs/` and rebuilds `Galaxy_Explorer.html` in the repository root. The measurement-error experiment uses 50 perturbations, seven candidate model orders, and 30 EM initialisations per fit; this is the most computationally intensive section.

To view the explorer without running the notebook, open `Galaxy_Explorer.html` in any modern browser. It embeds its data, styles and scripts and does not require a server or external service.

To rebuild the report PDF after editing `report.tex`, run `pdflatex -interaction=nonstopmode report.tex` twice from the repository root. The PDF uses the Latin Modern / pdfTeX style identified in the sample report.

## Main result and interpretation

The six-component one-dimensional Gaussian mixture has the lowest baseline BIC (440.10), but its advantage over the three-component solution is only 2.12 points. Across 50 matched-budget measurement-error perturbations, BIC selects K=6 in 50% of runs, K=3 in 36%, K=5 in 12%, and K=7 in 2%. Sky-coordinate HDBSCAN also aligns strongly with survey-field labels, indicating that clustering can reproduce the survey footprint.

These are candidate statistical groupings. The sample is small and non-uniformly observed; approximate redshift-space coordinates are not true real-space positions; and the analysis does not establish gravitationally bound systems. The Monte Carlo frequencies are conditional sensitivity results, not posterior probabilities.

## Data and references

The input is the Corona Borealis galaxy catalogue associated with the work of Postman, Huchra and Geller (1986), with the 82-object velocity subset discussed by Roeder (1990) and distributed in the `MASS` R package (`galaxies`). The documented 26,690/26,960 km/s catalogue discrepancy is retained as a provenance sensitivity check rather than silently corrected. Please cite the original sources when reusing the data or analysis.

- Postman, M., Huchra, J. P. & Geller, M. J. (1986). *Probes of large-scale structure in the Corona Borealis region*. The Astronomical Journal, 92, 1238–1247. https://doi.org/10.1086/114257
- Roeder, K. (1990). *Density estimation with confidence sets exemplified by superclusters and voids in the galaxies*. Journal of the American Statistical Association, 85(411), 617–624. https://doi.org/10.1080/01621459.1990.10474918
- Venables, W. N. & Ripley, B. D. (2002). *Modern Applied Statistics with S*, 4th ed. Springer.

## AI-use declaration

Research and coding: AI-assisted source discovery, reference verification, implementation and debugging. Analysis: AI-assisted diagnostic checks and interpretation. Report: AI-assisted drafting, formatting and paraphrasing. The student reviewed the notebook, data and results and takes responsibility for the final methodology, interpretations and conclusions.

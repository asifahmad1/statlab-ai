StatLab AI — Documentation

Advanced Statistical Analysis, Machine Learning and Data Visualization Studio · v1.2 (browser edition) · © 2026 Dr. Asif Ahmad

Figure 1. StatLab AI Data Import & Management module with the Food Science example dataset loaded (48 rows × 7 variables).

1. Purpose and audience

StatLab AI enables researchers without programming experience to import research datasets, clean and preprocess data, perform descriptive and inferential analyses, fit regression and machine-learning models, run PCA / factor analysis / clustering, produce publication-ready charts, and generate reports. It is designed for food science and technology, human nutrition and dietetics, food safety and quality, agricultural sciences, public health, life sciences, and social and behavioural sciences.

This browser edition is a single self-contained HTML file (statlab-ai.html). It runs entirely on the user's device: no server, no account, no data transmission, and it works offline once opened. All statistics are computed in JavaScript from the user's actual data using implemented formulas — results are never simulated or fabricated. Procedures that cannot be computed exactly in the browser are either labelled approximate in the output or listed as not included (Section 5).

2. Module map

Module (sidebar label)

What it does

Data Import

CSV/TSV/TXT/JSON upload (drag-and-drop or browse), paste data, 3 example datasets, editable spreadsheet, variable type/role editing, missing-value codes.

Data Cleaning

Quality summary (missing %, duplicates, IQR outliers), delete missing rows, remove duplicates, mean/median/mode imputation, outlier identify/winsorize/remove (IQR, z, modified z), transformations (ln, log10, sqrt, reciprocal, z-score, min–max, rank) as new columns, cleaning log, cleaned-CSV export.

Descriptive

Grouped descriptive statistics (mean, median, mode, geometric/harmonic mean, SD, variance, SE, range, quartiles, IQR, CV, skewness, kurtosis, MAD, percentiles) and categorical frequency tables.

Inferential

One-sample, Welch independent and paired t-tests; one-way ANOVA with pairwise comparisons; Mann–Whitney U; Wilcoxon signed-rank; Kruskal–Wallis; chi-square; Fisher's exact (2×2); normality screening (Shapiro–Francia approximation); Levene's test. Effect sizes, CIs and interpretation included.

Correlation

Pearson r, Spearman ρ, Kendall τ-b with p-values, 95% CIs, strength labels and a colour heatmap.

Regression & ML

OLS multiple regression, stepwise regression (forward selection, backward elimination and bidirectional stepwise; AIC, BIC, adjusted R² or p-value enter/remove criteria, with full selection-path table), polynomial (degree 2–6), ridge, lasso (coordinate descent), logistic regression, CART decision tree, random forest (bagged trees, out-of-bag score), 5-fold cross-validated model comparison, and OLS diagnostics (VIF, Durbin–Watson, Breusch–Pagan, Cook's distance, leverage, residual normality).

PCA · Factor · Clusters

PCA with visualization suite (scree plot with Kaiser line, cumulative-variance curve, PC1×PC2 scores scatter with optional group colouring, loadings bars, biplot, variable contributions) and EFA with visualization suite (scree + parallel analysis, loading heatmap, loadings per factor, factor diagram, communalities, factor-scores scatter); every chart downloadable as PNG and embedded in the HTML report. Approximate CFA screening; k-means.

Visualization

Canvas charts: histogram, boxplot by group, scatterplot with trend line, bar chart of group means ± SE, line chart, normal Q–Q plot, correlation heatmap. PNG download.

AI Assistant

Rule-based recommendations computed from the dataset's measured properties (types, missingness, skewness, normality, outliers, group structure) plus a methods Q&A knowledge base.

Report Generator

Collects every analysis run; downloads formatted HTML report, results-log CSV/JSON, and cleaned-data CSV.

About & Limits

Honest capability/limit list and a 10-minute tutorial.

Figure 2. Correlation module output (heatmap and pairwise table) on the Food Science example, captured from the delivered app.

3. Statistical methods (implementation notes)

Distributions: normal CDF via erf approximation; inverse normal via Acklam's rational approximation; t and F probabilities via the regularised incomplete beta function (continued fraction); chi-square via the regularised incomplete gamma function; t critical values by bisection.

Tests: Welch–Satterthwaite df for independent t; ANOVA sums of squares with η²/ω²; pairwise comparisons use pooled within-group variance with Bonferroni-adjusted p-values (labelled approximate — exact Tukey HSD needs the studentised-range distribution); Mann–Whitney/Wilcoxon/Kruskal–Wallis use tie-corrected normal approximations; Fisher's exact by hypergeometric enumeration.

Regression: OLS via normal equations with Gauss–Jordan inversion; ridge/lasso on standardised predictors (lasso by cyclic coordinate descent), coefficients back-transformed to original units; logistic regression by IRLS (Newton–Raphson) with odds ratios, AUC and McFadden pseudo-R²; CART trees by exhaustive SSE-reduction splits; random forest by bootstrap aggregation with √p feature subsampling and out-of-bag evaluation; model comparison by seeded 5-fold cross-validation on identical folds. Stepwise regression searches the candidate predictor pool by forward selection, backward elimination or bidirectional moves over OLS fits, optimising AIC (n·ln(SSE/n)+2p), BIC (n·ln(SSE/n)+p·ln n), adjusted R², or p-value entry/removal thresholds; every step (variable entered/removed, R², adjusted R², AIC, BIC, RMSE, model p) is tabulated, and the final model is reported with coefficients, SEs, t, p, 95% CIs, equation and diagnostics (VIF, Durbin–Watson, Breusch–Pagan, Cook's distance). The output carries an explicit caution that stepwise models can be unstable and final p-values are biased too small.

Multivariate: PCA/EFA from Jacobi eigen-decomposition of the correlation matrix; varimax rotation by pairwise planar rotations; KMO from partial correlations via the inverse correlation matrix; Bartlett's sphericity from the determinant; CFA screening estimates loadings from each construct's first principal component and derives approximate fit indices from residual correlations (labelled approximate everywhere it appears); k-means with seeded k-means++ initialisation on standardised variables. Visualization data are computed from the same engines: PC scores are standardised data projected on the eigenvectors; variable contributions are squared eigenvector elements; factor scores use the regression (Thurstone) method Z·R⁻¹·L; parallel analysis compares observed eigenvalues with 100 seeded simulated random datasets of identical n and p (mean and 95th percentile — Monte Carlo, labelled in-app). Biplot arrows are loadings scaled to the score range. Charts are canvas-rendered with per-chart PNG download.PCA/EFA from Jacobi eigen-decomposition of the correlation matrix; varimax rotation by pairwise planar rotations; KMO from partial correlations via the inverse correlation matrix; Bartlett's sphericity from the determinant; CFA screening estimates loadings from each construct's first principal component and derives approximate fit indices from residual correlations (labelled approximate everywhere it appears); k-means with seeded k-means++ initialisation on standardised variables.

Reproducibility: random procedures accept a seed (forest, k-means, CV folds) so runs can be repeated exactly.

Figure 3. PCA visualizations on the Food Science example (real app values): scree plot with Kaiser line, cumulative variance, variance per component. The app additionally draws PC scores, loadings, biplot and contributions.

Figure 4. Factor-analysis visualizations on the Food Science example (real app values): parallel analysis (retain 2 factors), rotated-loading heatmap, communalities.

4. Data handling and privacy

Uploaded/pasted data is held only in page memory; closing the tab discards it. Nothing is transmitted or stored.

Example datasets are illustrative teaching data generated with a seeded random-number generator and labelled as such in the app.

Missing values: blank cells and user-defined missing-value codes. Analyses use complete cases for the variables involved and report n.

Exports: cleaned dataset (CSV), chart images (PNG), report (HTML), results log (CSV/JSON).

5. Honest limits — not in this browser edition

The following from the full specification require validated server-side libraries (e.g. Python with SciPy/statsmodels/scikit-learn/semopy) and are not faked in this edition. The app states this in the relevant modules and in About & Limits:

Excel (.xlsx/.xls) direct import (save as CSV first); SPSS .sav, Stata .dta and R .rds import.

Two-way/factorial/repeated-measures ANOVA, ANCOVA, MANOVA; Friedman and McNemar tests; Dunnett and Games–Howell post-hoc tests.

Support vector regression, elastic net, Poisson/negative-binomial/quantile/robust/nonlinear regression.

Maximum-likelihood CFA/SEM (only an approximate screening is provided), principal-axis/ML factor extraction, promax/oblimin rotation.

KNN and multiple imputation, isolation-forest and Mahalanobis outlier screening, Box–Cox/Yeo–Johnson transformations.

Exact Tukey HSD p-values and exact Shapiro–Wilk test (labelled approximations are used instead).

User accounts, cloud storage and multi-user projects.

For confirmatory publication work, key results should be verified in R, SPSS, Stata or Python.

6. Verification performed for v1.2

Core mathematics extracted and unit-tested in Node.js against known values (32 checks, all passed): distribution critical values (t, F, χ², normal), Pearson/Spearman/Kendall, Welch t, ANOVA (F = 27 on a known dataset), chi-square, Fisher exact, OLS coefficient recovery, ridge shrinkage, lasso zeroing, logistic AUC, tree/forest recovery on a step function, PCA eigenvalues, EFA loadings, k-means blob recovery with silhouette, VIF, Durbin–Watson, outlier fences. Stepwise regression (v1.2) was additionally unit-tested in Node.js on a known dataset (y = 3 + 2x1 − 1.5x2 + noise, x3/x4 irrelevant, n = 80): forward, backward and bidirectional selection by AIC, BIC and p-value thresholds each selected exactly {x1, x2} and recovered the true coefficients (intercept 2.958); adjusted-R² selection also retained x3 because its partial |t| = 1.01 > 1 marginally raised adjusted R² (0.98314 → 0.98314), which is the correct behaviour of that criterion and is documented as a caution. AIC/BIC formulas were checked against manual computation and the forward-AIC path was strictly decreasing (147.2 → 83.0 → −177.5). v1.2 additions unit-tested in Node (15 checks, all passed): PC scores uncorrelated with variance equal to eigenvalues, contributions summing to 100%, communalities equal to summed squared loadings, regression factor scores tracking true simulated factors (r > .85), parallel analysis seeded-reproducible with random 95th percentiles above 1 for the first component.

The delivered page was opened in a browser audit (desktop and phone viewports, no console errors) and each module was driven live on the Food Science example: descriptive statistics, one-way ANOVA with pairwise table, correlation heatmap, OLS fit, 5-fold CV model comparison, EFA, k-means, chart drawing, and AI-assistant recommendations all produced computed output. For v1.2 the stepwise UI was driven through all 12 direction × criterion combinations on the Food Science example (SensoryScore; candidates Moisture, Protein, Texture): every combination selected Protein only (SensoryScore = 2.2092 + 0.4056·Protein, R² = 0.145, AIC −19.3 → −24.8) with selection-path table, warning and diagnostics rendered and no errors. v1.2 UI probe (29 checks, all passed) drove PCA and EFA on the Food Science example (pH, Moisture, Protein, Texture, SensoryScore; n = 48): all 12 charts rendered (6 PCA + 6 EFA) with PNG buttons, group colouring by Treatment, m = 1 and m = 3 edge cases, and report figure embedding. Verified values: eigenvalues 2.033, 1.301, 0.725, 0.629, 0.312 (PC1 40.7%, PC2 26.0%, cumulative 66.7%); parallel-analysis random 95th percentiles 1.594, 1.291, 1.088, 0.935, 0.733 → retain 2 factors; EFA communalities 0.667, 0.601, 0.784, 0.692, 0.591.

Known cosmetic limit: the editable spreadsheet and wide result tables scroll horizontally inside their own containers on narrow phone screens; the page itself does not overflow.

7. Files in this delivery

File

Contents

statlab-ai.html

The complete offline app (single file). Double-click to open in any modern browser.

StatLab-AI-Documentation.docx / .pdf

This documentation.

StatLab-AI-User-Guide.docx / .pdf

Illustrated beginner user guide with step-by-step procedures and troubleshooting.

ipo-pakistan/…-DRAFT.docx / .pdf

Filled IPO Pakistan draft forms (P-1, P-3A, specification, claims, abstract, drawings description, checklist). DRAFT — NOT FILED; CNIC, fees and signatures left blank for the applicant.

statlab-ai-embedded.html

Gzip-embedded SaaS build (76 KB, under the 150 KB Wix embed limit); decompresses in-browser to the identical v1.2 app. For hosting only — the full statlab-ai.html is the download.

StatLab AI v1.2 (browser edition) · © 2026 Dr. Asif Ahmad. All rights reserved.
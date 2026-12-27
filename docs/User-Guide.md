StatLab AI — User Guide

A beginner-friendly, illustrated guide · v1.2 (browser edition) · © 2026 Dr. Asif Ahmad

You do not need any programming experience. If you can use Excel, you can use StatLab AI: load data, click a module on the left, choose variables, and click the Run button. Every result comes with a plain-language Interpretation paragraph.

Figure 1. The Data Import screen. The Food Science example is loaded automatically so you can practise immediately.

Step 1 — Open the app

Double-click statlab-ai.html. It opens in your web browser and works offline. Your data never leaves your computer — nothing is uploaded anywhere. On a phone, the module menu appears as buttons at the top.

Step 2 — Load your data (Data Import)

Practise first: click “Load food science data”, “Load nutrition data” or “Load agriculture data”.

Your own file: drag a .csv, .tsv, .txt or .json file onto the dashed box, or click the box to browse. The first row must contain variable names.

Excel file? In Excel choose File → Save As → CSV (Comma delimited), then upload the CSV. SPSS/Stata/R files: export to CSV from those programs first.

Paste instead: copy cells in Excel, paste into the “Or paste data” box, and click “Load pasted data”.

If your data uses codes like -99 or NA for missing values, type them in “Missing-value codes” and click “Apply codes to current data”.

Check the spreadsheet preview. Click any cell to edit it; rename a variable in the dark header row. Shaded empty cells are missing.

In the Variables table, confirm each variable's Type (Continuous / Ordinal / Categorical / Nominal / Text). Types are detected automatically — change any that are wrong, because modules offer variables based on type.

Step 3 — Clean the data (Data Cleaning)

Read the Data quality summary: missing count and % per variable, duplicate rows, outlier counts.

Missing values: either “Delete rows with any missing” or impute — choose a variable and Mean/Median/Mode, then click “Impute”. Mode suits categories; mean/median suit numbers.

Duplicates: click “Remove duplicate rows” if the summary shows any you did not intend.

Outliers: choose a variable and method (IQR is a good default), click “Identify”, then decide: keep them, “Winsorize outliers” (pull extreme values to the fences), or “Remove outlier rows”. Never remove data silently — every action is written to the Cleaning log.

Transformations: to fix skew, create a log or square-root version of a variable. A new column (e.g. Glucose_ln) is added; your original column is untouched.

Click “Download cleaned dataset (CSV)” to save the cleaned data.

Step 4 — Describe your data (Descriptive)

Tick the numeric variables, optionally choose “Group by” (e.g. Treatment), and click “Run descriptive statistics”. You get n, mean, SD, SE, median, quartiles, CV%, skewness and more, per group. For categories, use “Show frequencies” to get counts and percentages. Report mean ± SD for roughly symmetric data, median (Q1–Q3) for skewed data.

Step 5 — Test differences (Inferential)

Your question

Choose this test

Is one group's mean different from a known value?

One-sample t-test

Do two independent groups differ? (e.g. Intervention vs Control)

Independent samples t-test (Welch); Mann–Whitney U if skewed

Did the same people/samples change? (before vs after)

Paired samples t-test; Wilcoxon signed-rank if skewed

Do 3+ groups differ? (e.g. four treatments)

One-way ANOVA; Kruskal–Wallis if skewed

Are two categorical variables associated?

Chi-square; Fisher's exact for small 2×2 tables

Is my variable normally distributed?

Normality (plus the Q–Q plot in Visualization)

Are group variances equal?

Levene's test

Pick the test, choose the variables, click “Run test”. Read the p-value together with the effect size (Cohen's d, η², Cramér's V) and the Interpretation paragraph — a tiny p-value with a tiny effect may not matter in practice.

Step 6 — Relationships (Correlation)

Tick two or more numeric variables, choose Pearson (linear, well-behaved data), Spearman (ranks; safer for skew) or Kendall, and click “Run correlation”. The heatmap shows strength and direction (teal positive, amber negative); the table gives each pair's coefficient, 95% confidence interval and p-value. Remember: correlation does not prove causation.

Figure 2. Correlation heatmap and pairwise results for the Food Science example.

Step 7 — Predict an outcome (Regression & ML)

Choose the Dependent variable (outcome) and tick Independent variables (predictors).

Start with “Multiple linear regression (OLS)” and click “Fit model”. Read the equation, coefficients with p-values, and R².

Click “Run diagnostics” to check multicollinearity (VIF), heteroscedasticity (Breusch–Pagan), autocorrelation (Durbin–Watson) and influential points (Cook's distance).

Try other models from the Model menu: Stepwise regression (automatic variable selection — see below), Polynomial (curved relationship, one predictor), Ridge/Lasso (many correlated predictors; lasso also selects variables), Logistic (yes/no outcome), Decision tree and Random forest (nonlinear patterns; read feature importance and out-of-bag R²).

Stepwise regression — how to run it: (1) Choose the Dependent variable and tick every candidate predictor you want considered. (2) In the Model menu choose “Stepwise regression (forward / backward / bidirectional)”. (3) Choose a Stepwise direction: Forward selection starts with no predictors and adds the best one at each step; Backward elimination starts with all predictors and removes the weakest; Bidirectional stepwise can both add and remove (a good default). (4) Choose a Stepwise selection criterion: AIC or BIC (lower is better; BIC penalises extra variables more strongly, so it tends to choose smaller models), Adjusted R² (higher is better), or p-value thresholds — then set “p to enter” (default 0.05) and “p to remove” (default 0.10). (5) Click “Fit model”.

Reading stepwise output: the Selection path table shows every step — variable entered or removed, the model variables at that step, R², adjusted R², AIC, BIC, RMSE and model p. Below it are the selected variables, final equation, coefficients with SE/t/p/95% CI, model summary and final-model diagnostics (VIF, Durbin–Watson, Breusch–Pagan, Cook's distance). Worked example: on the Food Science data with outcome SensoryScore and candidates Moisture, Protein, Texture, bidirectional stepwise by AIC enters Protein only (AIC −19.3 → −24.8; SensoryScore = 2.2092 + 0.4056·Protein, R² = 0.145).

Stepwise caution (also shown in the app): stepwise selection is exploratory. It can produce unstable models — a slightly different sample may select different variables — and the final p-values are biased too small because the same data chose the model. Adjusted R² can even retain a clearly non-significant variable if its |t| is just above 1. Treat the selected model as a hypothesis: validate it on new data or by cross-validation, and prefer AIC/BIC or theory-guided selection for reporting.

Figure 4. Stepwise regression selection path (bidirectional, AIC) on the Food Science example — Protein is selected; the instability caution is shown in the app output.

Click “Compare all models (5-fold CV)” to see which model predicts best on unseen data. Trust the CV scores, not in-sample R².

Step 8 — Structure and groups (PCA · Factor · Clusters)

PCA: tick numeric variables, set Components, optionally choose “Colour scores by” (e.g. Treatment), click “Run PCA + visualizations”. Read the scree plot (components above the red Kaiser = 1 line), cumulative-variance curve (80% benchmark), PC1×PC2 scores scatter, loadings bars, biplot (arrows = variables; points = samples) and variable contributions. Download any chart with its “Download PNG” button.

EFA: click “Run EFA + visualizations”. Check KMO (≥ 0.60 acceptable) and Bartlett (p < .05) first. In the parallel-analysis plot, retain factors whose teal observed eigenvalue sits above the red random 95th-percentile line. Then read the loading heatmap and per-factor bars (loadings ≥ 0.50 define a factor), the factor diagram (arrow thickness = loading strength), communalities (how much of each variable the factors explain) and the factor-scores scatter. Every chart downloads as PNG and is included in your HTML report.

CFA screening: type one construct per line, e.g.  Quality: pH, Texture, SensoryScore  — then click “Run approximate CFA screening”. This is a screening approximation only; confirm publishable models in lavaan/semopy/AMOS.

K-means: set Clusters (k) and click “Run k-means”. Compare silhouette values across k; profile clusters from their centres.

Figure 5. PCA visualizations (Food Science example): two components above the Kaiser line explain 66.7% of variance.

Figure 6. EFA visualizations (Food Science example): parallel analysis retains 2 factors; Protein and SensoryScore load on Factor 1, Texture and Moisture on Factor 2.

Step 9 — Charts (Visualization)

Choose a chart type and variables, click “Draw chart”, then “Download PNG” for your manuscript or slides. Boxplots suit group comparisons; scatterplots show relationships with a fitted line; Q–Q plots check normality; bar charts show group means ± SE (state “± SE” in your caption).

Figure 3. Visualization Studio on a phone screen — chart type, variables, Draw chart and Download PNG.

Step 10 — Ask the assistant (AI Assistant)

Click “Analyse my dataset & recommend methods” for recommendations computed from your data's actual properties (missingness, skewness, outliers, group counts). Or type a question such as “Which test compares two groups?” and click “Ask”.

Step 11 — Report (Report Generator)

Every analysis you run is collected automatically. Set a title and author, then “Download report (HTML)” for a formatted report you can share or print, “Results log (CSV/JSON)” for records, or “Cleaned data (CSV)” for the dataset. “Clear report” starts a fresh collection.

Worked example (10 minutes, Food Science data)

Data Import: the Food Science example is already loaded (48 samples, 4 treatments).

Data Cleaning: note the quality summary; identify outliers in SensoryScore with the IQR method.

Descriptive: tick pH, Texture, SensoryScore; Group by = Treatment; run.

Inferential: One-way ANOVA, outcome SensoryScore, grouping Treatment; run. Read η² and the pairwise table to see which treatments differ.

Correlation: tick all numeric variables; run Pearson; find the strongest pair in the heatmap.

Regression & ML: outcome SensoryScore, predictors Moisture, Protein, Texture; Fit model (OLS). Then choose Stepwise regression, direction Bidirectional, criterion AIC, and Fit model again — Protein alone is selected. Then Compare all models.

PCA · Factor · Clusters: tick pH, Moisture, Protein, Texture, SensoryScore; Colour scores by = Treatment; Run PCA + visualizations (2 components, 66.7% variance), then Run EFA + visualizations (parallel analysis retains 2 factors). Download the biplot and heatmap PNGs.

Visualization: Boxplot, X = SensoryScore, Group = Treatment; Draw chart; Download PNG.

Report Generator: download the HTML report containing everything above.

Troubleshooting

Problem

Solution

My Excel file will not load

Save it as CSV in Excel (File → Save As → CSV), then upload the CSV. .sav/.dta/.rds files must also be exported to CSV first.

A variable does not appear in a module's list

Its Type is probably wrong. In Data Import → Variables, set numeric variables to Continuous (or Ordinal).

“Grouping variable has 4 groups; this test needs exactly 2”

Use one-way ANOVA (or Kruskal–Wallis) for 3+ groups, as the message suggests.

“Singular matrix” when fitting regression

Predictors are perfectly collinear (e.g. one is an exact copy/sum of others) or too few rows. Remove a predictor or use Ridge.

Log transformation created missing values

Log is undefined for values ≤ 0; those cells become missing and the count is reported. Consider sqrt, or add a constant first via a spreadsheet edit.

Results differ slightly from SPSS/R

Check the labelled approximations (pairwise p-values, normality p). Exact procedures should agree to rounding; verify confirmatory results in a validated package.

I closed the tab and lost my data

Data lives only in page memory by design (privacy). Re-upload your file; download the cleaned CSV and HTML report before closing.

Stepwise selected no variables (or a surprising set)

That can be correct: with BIC or strict p-to-enter, no predictor may improve the criterion enough. Check the Selection path table, try AIC, and confirm candidates are ticked and numeric. Do not force variables in just to get significance — report the selection honestly.

Glossary (short)

p-value: probability of results at least as extreme if there were truly no effect. p < .05 is a convention, not proof.

Effect size: how big an effect is (Cohen's d, η², r, Cramér's V) — report it with every p-value.

Confidence interval: range of values compatible with the data; narrower = more precise.

R² / CV R²: variance explained in-sample / on unseen cross-validation folds. The CV figure is the honest prediction estimate.

VIF: variance inflation factor; > 5–10 signals multicollinearity among predictors.

KMO: sampling adequacy for factor analysis; ≥ 0.60 acceptable, ≥ 0.80 good.

Stepwise regression: automatic predictor selection by adding/removing one variable at a time (forward, backward or bidirectional). Exploratory only — models can be unstable and final p-values are biased too small.

AIC / BIC: information criteria balancing fit against model size (lower is better). BIC penalises extra variables more than AIC. Used here for stepwise selection.

Biplot: PCA plot overlaying sample scores (points) and variable loadings (arrows). Arrows in the same direction = positively correlated variables.

Parallel analysis: factor-retention check comparing observed eigenvalues with those from simulated random data of the same size; retain factors beating the random 95th percentile.

Communality: share of a variable's variance explained by the retained factors; uniqueness is the remainder.

StatLab AI v1.2 (browser edition) · © 2026 Dr. Asif Ahmad. All rights reserved.
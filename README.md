# Which EU country is the best place to start a business?

Factor Analysis and Cluster Analysis of 18 business-environment indicators for the 27 EU member states, 2021–2023.

![Python](https://img.shields.io/badge/Python-3.13%20%7C%203.14-3776AB?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?logo=scipy&logoColor=white)
![factor_analyzer](https://img.shields.io/badge/factor__analyzer-4B8BBE)
![pingouin](https://img.shields.io/badge/pingouin-4B8BBE)
![matplotlib | seaborn](https://img.shields.io/badge/matplotlib%20%7C%20seaborn-11557C)
![Data: Eurostat | OECD](https://img.shields.io/badge/data-Eurostat%20%7C%20OECD-003399)

## Executive summary

This project asks which EU member state offers the best conditions for starting a new company. We built a panel of 18 Eurostat and OECD indicators for the 27 member states over 2021–2023, reduced it to five latent dimensions with Factor Analysis, and grouped the countries with Ward's hierarchical clustering refined by K-means. When entry costs and financing get priority, Estonia, Lithuania and Malta form the most favourable group. They combine the highest start-up dynamism, the lowest labour costs and taxes, and the best financing conditions, but also the lowest first-year survival of new firms. Within that group Malta has the most balanced profile in 2023, while Cyprus and the Netherlands are the alternative for founders who care more about firm survival and a rich market than about entry costs.

## Dataset and preprocessing

The dataset (`AD_GroupM_Dataset.xlsx`, sheet `Dataset`) has 81 rows, one per country and year (27 countries × 2021, 2022, 2023), and 18 numeric indicators. Seventeen come from the Eurostat database; venture capital investment comes from the OECD Data Explorer. The indicators cover five themes:

| Theme | Indicators |
|---|---|
| Business dynamics | Birth_Rate, Death_Rate, Survival_Rate, New_Firm_Jobs |
| Innovation & digital | Business_R&D, HighTech_Employment, Ecommerce_Firms |
| Costs | Labour_Cost_Hour, Electricity_Price, Interest_Rate_10Y, Tax_Burden, Price_Level |
| Market & people | GDP_per_capita, Tertiary_Education, Self_Employment, Unemployment, KIA_Employment |
| Finance | Venture_Capital |

Definitions, units, dataset codes and source links for every indicator are in [`DATA_DICTIONARY.md`](DATA_DICTIONARY.md). The sheet `Metadata` in the Excel file holds the same information.

Preprocessing steps, in the order they run in the notebook:

1. Values that Eurostat flags as estimated were entered as missing, so that every filled-in value comes from the same documented procedure. This left 15 missing values in six blocks: `New_Firm_Jobs` for Germany (all three years), `Survival_Rate` for Ireland (all three years), `Venture_Capital` for Cyprus and Malta (all three years each), and `Electricity_Price` (2022–2023) and `Business_R&D` (2022) for Austria.
2. Quality checks: no duplicate country-year rows, and all 27 countries are present in each year.
3. Standardization: all 18 indicators were converted to z-scores with `StandardScaler`, because their units range from euros per hour to PPS per capita to index points.
4. Imputation: `KNNImputer` with k = 5 on the standardized data, then transformed back to the original units. In four of the six blocks the country has no observed value at all, so those values are estimates from the five most similar country-years.
5. Outliers: the IQR rule (below Q1 − 1.5×IQR or above Q3 + 1.5×IQR) flagged 34 values, which reduce to 17 country-variable pairs. Most belong to Ireland (8), Luxembourg (7) and Greece (6). All were kept, since they are real values and the cross-country differences are what the study measures.

### Why Ireland and Luxembourg get a separate sensitivity check

The two countries are extreme on the development factor (mean scores of +2.32 and +3.61) and at opposite ends of the digital factor (+2.68 and −2.13). Ireland's GDP per capita is partly driven by the activity of multinational companies, so it overstates what a small new firm would find there. We tested their influence twice:

- In the Factor Analysis we re-estimated the final model without the 20 country-years that contain an outlier (61 observations left). Fit improved (KMO 0.72, RMSR 0.049, 83% of variance), and the first three factors kept the same defining variables. The financing factor shrank to the interest rate alone and the digital factor disappeared, so F4 and F5 are read with more caution. All 81 observations stay in the final model.
- In the Cluster Analysis, a first run with all 27 countries gave Ireland and Luxembourg a cluster each and squeezed the other 25 countries into four groups, merging Estonia, Lithuania and Malta with France, Latvia and Portugal. The overall R² (0.669) was close to the final solution's (0.675), but part of it came from isolating two countries. Both were therefore removed from the clustering and profiled separately.

## Methodology

The analysis runs in one notebook, `AD_GroupM_Notebook.ipynb`, in three parts (Exploratory Analysis, Factor Analysis, Cluster Analysis).

1. Exploratory analysis. Descriptive statistics with skewness and kurtosis, histograms, the 27-country average by year, a 2023 z-score heatmap, the Pearson correlation matrix and a partial correlation matrix (`pingouin.partial_corr`, each pair controlling for the other 16 indicators). Labour cost and the price level correlate at 0.95, an early sign of multicollinearity.
2. Factorability. The Kaiser-Meyer-Olkin measure (`factor_analyzer.calculate_kmo`), overall and per variable. With all 18 indicators the overall KMO is 0.674, but `Electricity_Price` (0.42) and `Unemployment` (0.45) fall below the 0.5 threshold.
3. Factor Analysis. Four variable sets were compared, each with principal-component extraction (`FactorAnalyzer(method='principal')`). The choice used the Kaiser criterion, cumulative variance, the scree plot, the root mean square of residuals (RMSR), communalities and how readable the factors were.

   | Model | Variables | Factors | KMO | Min. KMO | Eigenvalues > 1 | Variance explained | RMSR |
   |---|---|---|---|---|---|---|---|
   | A: all indicators | 18 | 6 | 0.674 | 0.42 | 6 | 81.0% | 0.056 |
   | B: without Electricity_Price, Unemployment | 16 | 5 | 0.692 | 0.56 | 5 | 79.3% | 0.062 |
   | **C: B without Price_Level (final)** | **15** | **5** | **0.635** | **0.50** | **5** | **78.6%** | **0.066** |
   | D: B without Labour_Cost_Hour | 15 | 5 | 0.663 | 0.47 | 4 | 78.6% | 0.065 |

   Model C keeps the same five factors as Model B with one redundant variable fewer, and it retains labour cost, the cost a new firm pays directly. The five retained eigenvalues are 5.05, 2.81, 1.60, 1.32 and 1.02. Varimax was kept as the rotation after comparing it with Quartimax and Promax: the Promax factor correlations lie between −0.29 and 0.22, except development with digital intensity (0.44). Factor scores were computed for all 81 country-years, with the signs of F2 and F3 aligned to the interpretation.
4. Cluster Analysis. Each country is represented by the mean of its factor scores over 2021–2023; 92–99% of the variance of F1, F2, F3 and F5 lies between countries (72% for F4). The means were standardized, and five linkage methods (single, complete, average, centroid, Ward) were compared on R² for 2 to 10 clusters. Ward had the highest R² at every cluster count (tied with complete linkage at eight). Six clusters were chosen: the first large jump in merge distance comes between six and five clusters, and the R² gain flattens after six. The six Ward centroids then seeded `KMeans`. Stability was checked with the other linkage methods and by re-running the procedure on the 75 individual country-years.
5. Cluster maps. Four scatter plots place each country on two factors at a time, with its flag (`flags/`) and a dashed convex hull around each cluster (`matplotlib` `OffsetImage` and `scipy.spatial.ConvexHull`). These are factor-plane maps, not geographic maps. The plotting code for these four maps was written with help from an AI tool, as disclosed in the notebook and the report.
6. Choosing the best cluster. F2 was reversed so that a high value is good on every factor, and the clusters were compared on all five.

## Key findings

### Five dimensions describe the business environment

Together they explain 78.6% of the variance of the 15 indicators in the final model.

| Factor | Main indicators (rotated loading) | A high score means |
|---|---|---|
| F1 Economic development & knowledge economy | GDP per capita (0.89), knowledge-intensive employment (0.81), tertiary education (0.78), labour cost (0.53), high-tech employment (0.50) | A richer market with more skilled workers (better) |
| F2 Firm turnover | Death rate (0.84), birth rate (0.50); survival rate (−0.82), self-employment (−0.58) | More closures and lower survival (worse) |
| F3 Start-up dynamism vs cost & tax | Jobs in new firms (0.79), birth rate (0.72); tax burden (−0.76), business R&D (−0.71), labour cost (−0.71) | More new firms with lower labour costs and taxes (better) |
| F4 Financing conditions | Venture capital (0.71); 10-year bond yield (−0.67) | More venture capital and cheaper credit (better) |
| F5 Digital & high-tech intensity | E-commerce firms (0.80), high-tech employment (0.78), business R&D (0.50) | More digital firms and tech workers (better) |

F4 is the only factor with a sizeable time component: 18% of its variance lies between years. Its EU average fell from +0.53 in 2021 to −0.50 in 2023, as the average 10-year bond yield rose from 0.50% to 3.73% and average venture capital investment (as a share of GDP) fell by 49%. Over the same period average hourly labour cost rose 12.5% and the electricity price for firms rose 56.2%.

### Six country profiles

K-means, seeded with the Ward centroids, moved no country. The final solution explains 67.5% of the variance of the five factors (R² = 0.675). F3 separates the clusters most (R² 0.85) and F4 least (0.53).

| # | Cluster | Countries | What sets it apart (cluster mean vs EU-27 mean, 2021–2023) |
|---|---|---|---|
| 0 | Emerging economies with weak financing | Bulgaria, Croatia, Czechia, Hungary, Italy, Poland, Romania, Slovakia, Slovenia, Spain | Cheap labour (€16.2/h vs €25.4/h) but the highest borrowing cost (10-year yield 3.27% vs 2.29%) |
| 1 | Greece: low turnover | Greece | Lowest firm death rate (2.8% vs 7.9%); self-employment at 26.9% of employment vs 12.7% |
| 2 | Rich, expensive and digital | Austria, Belgium, Denmark, Finland, Germany, Sweden | Labour €42.0/h and tax at 43.5% of GDP; highest digital intensity |
| 3 | Developed and stable | Cyprus, Netherlands | 93.2% of new firms survive their first year vs 82.2%; highest F1 |
| 4 | High turnover, low digital | France, Latvia, Portugal | Birth rate 14.8% and death rate 10.8%; e-commerce firms 18.0% vs 24.7% |
| 5 | Dynamic start-up hubs | Estonia, Lithuania, Malta | Birth rate 17.7% vs 11.1%, labour €15.3/h, tax 31.3% of GDP, venture capital 0.17% of GDP vs 0.07%; survival only 75.3% |
| – | Not clustered (outliers) | Ireland, Luxembourg | Profiled separately (see below) |

![Mean factor score of each cluster](assets/cluster_mean_factor_scores.png)

*Mean factor score of each cluster. Row numbers match the table above; 0 is the average of the 27 countries, and F2 is better when low.*

![Ward dendrogram of the 25 clustered countries](assets/dendrogram_ward_25_countries.png)

*Ward dendrogram of the 25 clustered countries; the red line cuts it into six clusters.*

The groups held up under the stability checks. Complete linkage gives almost the same solution (only Slovenia and Belgium move), and 71 of the 75 country-years fall in the same cluster as their country, with 22 of 25 countries keeping all three years together. The start-up hubs stay together under complete and centroid linkage but split under average linkage, so the best cluster is less stable than Greece, Cyprus with the Netherlands, or the rich and digital group.

### The main trade-off: easy entry against firm survival

![Clusters on the plane of F3 and F2](assets/cluster_map_dynamism_vs_turnover.png)

*Countries on F3 (dynamism vs cost and tax, right = better) and F2 (firm turnover, inverted so that up = fewer closures).*

The start-up hubs sit furthest to the right, where starting a firm is cheap and common, but low on the chart, where many firms close. The Netherlands and the rich, expensive countries are the reverse. Greece, Cyprus, Slovakia, Croatia and Ireland fall in the top-right quadrant on these two factors, but each is weaker on financing or digital intensity, which is why the final choice uses all five factors.

### Where to start a business

| Cluster | F1 | −F2 | F3 | F4 | F5 | Mean |
|---|---|---|---|---|---|---|
| Greece: low turnover | −0.94 | 2.55 | 0.79 | 0.86 | −1.10 | 0.43 |
| Developed and stable | 0.96 | 1.20 | 0.12 | 0.10 | −0.27 | 0.42 |
| Dynamic start-up hubs | −0.02 | −0.95 | 1.52 | 0.92 | 0.56 | 0.41 |
| Rich, expensive and digital | −0.10 | −0.08 | −1.41 | 0.46 | 0.71 | −0.08 |
| Emerging, weak financing | −0.61 | 0.13 | 0.13 | −0.66 | −0.18 | −0.24 |
| High turnover, low digital | −0.04 | −1.09 | 0.23 | 0.42 | −1.02 | −0.30 |

*Cluster means with F2 reversed, so that higher is better in every column.*

With equal weights, Greece, Cyprus with the Netherlands, and the start-up hubs are level (0.43, 0.42 and 0.41). The hubs are the only cluster above the EU average on F3, F4 and F5 at once, with the highest F3 (+1.52) and F4 (+0.92). Since the question is where to start a business, we gave priority to entry costs and financing (F3 and F4), which puts **Estonia, Lithuania and Malta** first. Cyprus and the Netherlands remain the better choice for a founder who weighs firm survival and market wealth above entry costs.

Inside the best cluster, the 2023 figures point to Malta:

| Indicator (2023) | Estonia | Lithuania | Malta | EU-27 mean |
|---|---|---|---|---|
| Survival_Rate (%) | 72.77 | 67.54 | 80.93 | 81.67 |
| Birth_Rate (%) | 14.26 | 19.63 | 17.13 | 10.95 |
| Labour_Cost_Hour (EUR) | 18.30 | 14.80 | 17.10 | 26.94 |
| Tax_Burden (% of GDP) | 34.20 | 31.80 | 26.70 | 36.92 |

- Malta keeps 81% of new firms alive after one year, close to the EU mean, and has the lowest tax burden of the three. Its F3 rose from +1.44 in 2021 to +1.90 in 2023 and its F5 from +0.22 to +1.01. Its weak point is financing (F4 of −0.13 in 2023), and its venture capital values are entirely imputed.
- Estonia has the best 2021–2023 average, mainly because its F4 (+2.03) is the highest in the EU. Most of that advantage comes from 2021–2022: F4 fell from +3.87 to +0.11 and F3 from +2.83 to +0.79 between 2021 and 2023.
- Lithuania has the highest firm turnover in the EU (F2 of +2.00 in 2023), with the highest birth rate and the lowest survival of the three.

![Factor scores of Estonia, Lithuania and Malta by year](assets/best_cluster_factor_trends.png)

*Factor scores of the three start-up hubs by year (F2 reversed; dashed line = average of the 27 countries).*

### Ireland and Luxembourg

Ireland's mean profile looks strong for a new business: high development (F1 +2.32), high dynamism with the lowest tax burden in the EU (F3 +1.44), the most digital economy (F5 +2.68) and below-average turnover (F2 −0.46). Its weak point is financing (F4 −1.15). Two caveats apply: multinational activity inflates its GDP per capita, and its survival rate is entirely imputed. Luxembourg is the richest country (F1 +3.61) but the least digital (F5 −2.13), and close to average on the other factors.

### Limitations

- The 81 observations are 27 countries observed three times, so they are not independent, and there are about five observations per variable.
- The final KMO (0.635) is acceptable but not strong, and F4 and F5 depend partly on the most extreme countries.
- Some decisive values are imputed: venture capital for Malta and Cyprus, survival for Ireland, jobs in new firms for Germany.
- The cluster R² (0.675) is moderate, and the ranking of the top three clusters depends on giving priority to F3 and F4.
- 2021–2023 covers the energy crisis and a fast rise in interest rates, and national averages hide differences between sectors and regions.

## Repository structure

```
eu-startup-analysis/
├── AD_GroupM_Notebook.ipynb      # full analysis: exploratory, factor and cluster analysis
├── AD_GroupM_Dataset.xlsx        # sheet "Dataset" (81 rows x 22 columns) and sheet "Metadata"
├── AD_GroupM_Report.pdf          # 42-page written report
├── flags/                        # 28 flag images used in the cluster maps (at.png ... sk.png, eu.png)
├── assets/                       # charts exported from the notebook outputs for this README
│   ├── best_cluster_factor_trends.png
│   ├── cluster_map_dynamism_vs_turnover.png
│   ├── cluster_mean_factor_scores.png
│   └── dendrogram_ward_25_countries.png
├── DATA_DICTIONARY.md            # definition, unit and source of each indicator
├── README.md
├── requirements.txt
└── .gitignore
```

## Setup and reproduction

```bash
git clone https://github.com/tvrchee/eu-startup-analysis.git
cd eu-startup-analysis

python -m venv .venv
source .venv/bin/activate          # macOS / Linux
# .venv\Scripts\activate           # Windows (cmd or PowerShell)

pip install -r requirements.txt
jupyter notebook AD_GroupM_Notebook.ipynb
```

There is a single notebook. Run it from the repository root, top to bottom (Kernel → Restart Kernel and Run All Cells), because it reads `AD_GroupM_Dataset.xlsx` and `flags/` through relative paths. To execute it without opening the browser:

```bash
jupyter nbconvert --to notebook --execute AD_GroupM_Notebook.ipynb --output AD_GroupM_Notebook_executed.ipynb
```

The notebook was last run on Python 3.14. A clean run in a fresh environment built from `requirements.txt` (Python 3.13, scikit-learn 1.7.2, pandas 3.1.2) reproduced every printed result and took about 20 seconds. `scikit-learn` is capped below 1.8 because `factor_analyzer` 0.5.1 still passes the `force_all_finite` argument that scikit-learn 1.8 removed. On Windows, scikit-learn prints a KMeans memory-leak warning; it does not affect the results.

## Team and license

Group project for the Data Analysis course (2026/2027) at NOVA Information Management School (NOVA IMS), Universidade Nova de Lisboa, delivered in December 2026 by Group M.

| Contributor | GitHub | LinkedIn |
|---|---|---|
| Elena Sofia Grimaldi | [GitHub](https://github.com/USERNAME) | [LinkedIn](https://www.linkedin.com/in/USERNAME) |
| Essanjo Quissanga | [GitHub](https://github.com/USERNAME) | [LinkedIn](https://www.linkedin.com/in/USERNAME) |
| Fernanda Torquetto | [GitHub](https://github.com/USERNAME) | [LinkedIn](https://www.linkedin.com/in/USERNAME) |
| Francesco Turchetto | [@tvrchee](https://github.com/tvrchee) | [LinkedIn](https://www.linkedin.com/in/USERNAME) |
| Guilherme Sousa | [GitHub](https://github.com/USERNAME) | [LinkedIn](https://www.linkedin.com/in/USERNAME) |

The code in this repository is released under the MIT License. The indicator data come from Eurostat and the OECD and remain subject to their reuse policies; cite the original sources when reusing them.

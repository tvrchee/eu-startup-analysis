# Data dictionary

`AD_GroupM_Dataset.xlsx` has two sheets. `Dataset` holds the data: 81 rows (27 EU member states × 2021, 2022, 2023) and 22 columns, 4 identifiers and 18 indicators. `Metadata` lists the description, unit, theme, dataset code and source link of each indicator, and is the origin of the tables below.

## Identifier columns

| Column | Description | Example |
|---|---|---|
| `ID` | Country code and year | `AT_2021` |
| `Country_Code` | Two-letter Eurostat country code (Greece is `EL`) | `AT` |
| `Country` | Country name in English | `Austria` |
| `Year` | Reference year | `2021` |

## Indicators

All 18 indicators are annual values for 2021–2023. Expected effect is the reading for someone starting a business, fixed before the analysis: + means higher is better, − means higher is worse, ? means ambiguous. The last column shows how each indicator enters the final factor model (Model C, Varimax loadings with absolute value of at least 0.5).

| Variable | Indicator description | Category | Source (dataset code) | Unit | Period | Expected effect | Final factor model |
|---|---|---|---|---|---|---|---|
| `Birth_Rate` | Enterprise births as % of active enterprises | Business dynamics | Eurostat ([bd_l_form](https://ec.europa.eu/eurostat/databrowser/view/bd_l_form/default/table?lang=en)) | % | 2021–2023 | ? (dynamic, but more competition) | F3 (0.72), F2 (0.50) |
| `Death_Rate` | Enterprise deaths as % of active enterprises | Business dynamics | Eurostat ([bd_l_form](https://ec.europa.eu/eurostat/databrowser/view/bd_l_form/default/table?lang=en)) | % | 2021–2023 | − | F2 (0.84) |
| `Survival_Rate` | Share of enterprises born in the reference year that survived one year | Business dynamics | Eurostat ([bd_size](https://ec.europa.eu/eurostat/databrowser/view/bd_size/default/table?lang=en)) | % | 2021–2023 | + | F2 (−0.82) |
| `New_Firm_Jobs` | Persons employed in newly born enterprises as % of persons employed in active enterprises | Business dynamics | Eurostat ([bd_l_form](https://ec.europa.eu/eurostat/databrowser/view/bd_l_form/default/table?lang=en)) | % | 2021–2023 | + | F3 (0.79) |
| `Business_R&D` | Business enterprise expenditure on R&D | Innovation & digital | Eurostat ([rd_e_gerdtot](https://ec.europa.eu/eurostat/databrowser/view/rd_e_gerdtot/default/table?lang=en)) | % of GDP | 2021–2023 | + | F3 (−0.71), F5 (0.50) |
| `HighTech_Employment` | Employment in high-technology sectors | Innovation & digital | Eurostat ([htec_emp_nat2](https://ec.europa.eu/eurostat/databrowser/view/htec_emp_nat2/default/table?lang=en)) | % of total employment | 2021–2023 | + | F5 (0.78), F1 (0.50) |
| `Ecommerce_Firms` | Enterprises with 10 or more employees that have e-commerce sales | Innovation & digital | Eurostat ([isoc_ec_eseln2](https://ec.europa.eu/eurostat/databrowser/view/isoc_ec_eseln2/default/table?lang=en)) | % of enterprises | 2021–2023 | + | F5 (0.80) |
| `Labour_Cost_Hour` | Hourly labour cost | Costs | Eurostat ([lc_lci_lev](https://ec.europa.eu/eurostat/databrowser/view/lc_lci_lev/default/table?lang=en)) | EUR per hour | 2021–2023 | − | F3 (−0.71), F1 (0.53) |
| `Electricity_Price` | Electricity price for non-household consumers, 500–1,999 MWh band, excluding VAT (mean of the two half-years) | Costs | Eurostat ([nrg_pc_205](https://ec.europa.eu/eurostat/databrowser/view/nrg_pc_205/default/table?lang=en)) | EUR per kWh | 2021–2023 | − | Dropped (KMO 0.42) |
| `Interest_Rate_10Y` | Long-term (10-year) government bond yield, EMU convergence criterion; proxy for the cost of borrowing | Costs | Eurostat ([irt_lt_mcby_a](https://ec.europa.eu/eurostat/databrowser/view/irt_lt_mcby_a/default/table?lang=en)) | % | 2021–2023 | − | F4 (−0.67) |
| `Tax_Burden` | Total receipts from taxes and social contributions | Costs | Eurostat ([gov_10a_taxag](https://ec.europa.eu/eurostat/databrowser/view/gov_10a_taxag/default/table?lang=en)) | % of GDP | 2021–2023 | − | F3 (−0.76) |
| `Price_Level` | Price level index for GDP | Costs | Eurostat ([prc_ppp_ind](https://ec.europa.eu/eurostat/databrowser/view/prc_ppp_ind/default/table?lang=en)) | Index (EU27 = 100) | 2021–2023 | − | Dropped (r = 0.95 with `Labour_Cost_Hour`) |
| `GDP_per_capita` | Gross domestic product per capita | Market & people | Eurostat ([nama_10_pc](https://ec.europa.eu/eurostat/databrowser/view/nama_10_pc/default/table?lang=en)) | PPS per capita | 2021–2023 | ? (richer, but more expensive) | F1 (0.89) |
| `Tertiary_Education` | Population aged 25–34 with tertiary education (ISCED 5–8) | Market & people | Eurostat ([edat_lfse_03](https://ec.europa.eu/eurostat/databrowser/view/edat_lfse_03/default/table?lang=en)) | % | 2021–2023 | + | F1 (0.78) |
| `Self_Employment` | Self-employed people aged 15–64 | Market & people | Eurostat ([lfsa_esgan](https://ec.europa.eu/eurostat/databrowser/view/lfsa_esgan/default/table?lang=en)) | % of total employment | 2021–2023 | ? | F2 (−0.58) |
| `Unemployment` | Unemployed people aged 15–74 | Market & people | Eurostat ([une_rt_a](https://ec.europa.eu/eurostat/databrowser/view/une_rt_a/default/table?lang=en)) | % of labour force | 2021–2023 | ? (weak economy, but more workers available) | Dropped (KMO 0.45) |
| `KIA_Employment` | Employment in knowledge-intensive activities | Market & people | Eurostat ([htec_kia_emp2](https://ec.europa.eu/eurostat/databrowser/view/htec_kia_emp2/default/table?lang=en)) | % of total employment | 2021–2023 | + | F1 (0.81) |
| `Venture_Capital` | Venture capital investments, all stages (seed, start-up and later stage) | Finance | OECD ([DSD_VC@DF_VC_INV](https://data-explorer.oecd.org/vis?lc=en&df%5bds%5d=dsDisseminateFinalDMZ&df%5bid%5d=DSD_VC%40DF_VC_INV&df%5bag%5d=OECD.SDD.TPS&df%5bvs%5d=1.0&dq=AUT%2BBEL%2BBGR%2BCZE%2BDEU%2BDNK%2BESP%2BEST%2BFIN%2BFRA%2BGRC%2BHRV%2BHUN%2BIRL%2BITA%2BLTU%2BLUX%2BLVA%2BNLD%2BPOL%2BPRT%2BROU%2BSVK%2BSVN%2BSWE.VC_INV_MKT._T.PT_B1GQ.A&pd=2021%2C2023&to%5bTIME_PERIOD%5d=false)) | % of GDP | 2021–2023 | + | F4 (0.71) |

Factor labels: F1 economic development & knowledge economy, F2 firm turnover, F3 start-up dynamism vs cost & tax, F4 financing conditions, F5 digital & high-tech intensity. The `Metadata` sheet links to the custom Eurostat extracts the group downloaded; the links above open the full Eurostat datasets.

## Missing values

Values that Eurostat flags as estimated were entered as missing, so the raw `Dataset` sheet has 15 empty cells. The notebook fills them with `KNNImputer` (k = 5) on standardized data; the Excel file itself is left unimputed.

| Variable | Country | Years missing | Missing values |
|---|---|---|---|
| `Survival_Rate` | Ireland | 2021, 2022, 2023 | 3 |
| `New_Firm_Jobs` | Germany | 2021, 2022, 2023 | 3 |
| `Venture_Capital` | Cyprus | 2021, 2022, 2023 | 3 |
| `Venture_Capital` | Malta | 2021, 2022, 2023 | 3 |
| `Electricity_Price` | Austria | 2022, 2023 | 2 |
| `Business_R&D` | Austria | 2022 | 1 |

In the first four rows the country has no observed value for that indicator, so the imputed values are estimates from the most similar country-years. Malta's venture capital and Ireland's survival rate feed directly into the final recommendation and should be read with that in mind.

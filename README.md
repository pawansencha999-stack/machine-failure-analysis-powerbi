# Machine Failure Analysis in Power BI (AI4I 2020)

This is an interactive two-page Power BI dashboard that examines which operating conditions of a milling process are associated with machine failure, and which failure mechanisms are recorded. It is a team mini project for the Data Analytics course (26ARE203), Department of Automation and Robotics Engineering, Amrita School of Engineering, Coimbatore.

![Overview page of the dashboard](docs/images/dashboard_overview.png)

![Failure Mode Diagnostics page of the dashboard](docs/images/dashboard_failure_modes.png)

## What we did

1. **Import:** loaded the CSV with Get Data > Text/CSV into the Power Query Editor. The folder path is stored in a `ProjectFolder` parameter so the report refreshes from any location.
2. **Clean:** set the data type of every column, checked for duplicate UDI values and for missing or error values (none were found), and renamed six columns to formula-friendly names. No rows were removed.
3. **Transform:** added derived columns: `FailureStatus`, `ProductType`, `ToolWearBand`, `TorqueBand`, `TempDiffK` (process minus air temperature), `PowerW` (torque × 2π × rpm / 60), `StrainMinNm` (tool wear × torque) and `FailureMode`.
4. **Measure:** wrote DAX measures for total records, failure records, failure rate and averages of tool wear, torque, power and temperature difference.
5. **Visualise:** built two report pages with KPI cards, bar and column charts, scatter plots and slicers.

Failure rate is reported in place of raw counts throughout, because the product types differ greatly in size (6,000 L, 2,997 M and 1,003 H records).

## Findings

- 339 of the 10,000 records (3.39%) are failures. The failure rate falls as product quality rises: 3.92% for Low, 2.77% for Medium and 2.09% for High.
- Failed records average 143.8 minutes of tool wear, against 106.7 minutes for normal records. Above 200 minutes, the failure rate rises to 15.36%, more than six times the rate in the lower bands.
- Failure rate against torque is U-shaped. It is lowest between 20 and 40 Nm (0.59%) and highest above 60 Nm (41.84%). Most failures below 20 Nm are power failures.
- Heat dissipation is the most common single failure mode (106 failed records), followed by power (80), overstrain (78) and tool wear (42).
- Using the derived columns, the documented heat-dissipation, power and overstrain rules reproduce the dataset's failure-flag counts exactly (115, 95 and 98 records).

The full results and limitations are in [`docs/Results_Summary.docx`](docs/Results_Summary.docx), and the presentation is in [`docs/Machine_Failure_Analysis.pptx`](docs/Machine_Failure_Analysis.pptx).

## Repository contents

| Path | What it holds |
|---|---|
| `Machine_Failure_Analysis.pbip` | Open this in Power BI Desktop to load the report |
| `Machine_Failure_Analysis.Report/` | Report pages and visuals, in Power BI's text-based PBIR format |
| `Machine_Failure_Analysis.SemanticModel/` | Power Query steps, columns and DAX measures |
| `ai4i2020.csv` | The AI4I 2020 dataset, unchanged |
| `docs/` | Results summary, presentation and dashboard screenshots |

## How to open the report

1. Download or clone this repository.
2. Open `Machine_Failure_Analysis.pbip` in an up-to-date Power BI Desktop (free from the Microsoft Store).
3. Go to Home > Transform data > Edit parameters and set `ProjectFolder` to the folder that holds `ai4i2020.csv`. The path must end with a backslash, for example `D:\Projects\machine-failure-analysis-powerbi\`.
4. Click Close & Apply, then Home > Refresh. The Overview page should show 10K records, 339 failures, a 3.39% failure rate and an average tool wear of 108.0.

If an older Power BI Desktop refuses to open the file, turn on "Power BI Project (.pbip) save option" and "Store reports using enhanced metadata format (PBIR)" under File > Options and settings > Options > Preview features, then restart Power BI Desktop.

## Data and limitations

The data come from the AI4I 2020 Predictive Maintenance Dataset, published by the UCI Machine Learning Repository under a CC BY 4.0 licence. The records are synthetic, generated to resemble industrial data, so the findings describe this dataset and not a real machine. The analysis is descriptive. It shows associations, not causes, and no predictive model was trained.

## References

1. UCI Machine Learning Repository, "AI4I 2020 Predictive Maintenance Dataset," 2020. DOI: [10.24432/C5HS5C](https://doi.org/10.24432/C5HS5C).
2. Stephan Matzka, "Explainable Artificial Intelligence for Predictive Maintenance Applications," in Proc. 2020 Third International Conference on Artificial Intelligence for Industries (AI4I), Irvine, CA, USA, IEEE, 2020, pp. 69–74.

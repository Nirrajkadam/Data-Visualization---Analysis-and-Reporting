# HR data analysis and reporting

This project uses pandas to summarize 161 employee records and generate an Excel dashboard, static charts and data for a browser dashboard.

## Explore the results

- **Browser dashboard** — Download the repository and open [index.html](Hr-data-analysis/index.html) in a browser. Keep [data.js](Hr-data-analysis/data.js) and the other dashboard files together. The page loads Chart.js from a CDN, so the charts require internet access.
- **Excel dashboard** — Open [the workbook](Hr-data-analysis/HR_Data_Visualization.xlsx). The `Employee_Data` sheet contains the records and `Dashboard` contains the charts.
- **Python analysis** — The [notebook](Hr-data-analysis/HR_Data_Analysis.ipynb) covers demographics, salaries, job titles and joining dates.

## What the data shows

The workbook contains 88 women and 73 men. Of the 161 records, 142 fall in the 21–40 age group. The mean salary across all records is $54,231, rounded to the nearest dollar.

| Education | Records | Mean salary |
| --- | ---: | ---: |
| Master's degree | 29 | $67,038 |
| Bachelor's degree | 49 | $53,882 |
| Diploma | 41 | $51,046 |
| High school diploma | 42 | $48,905 |

These averages describe the groups in the workbook. They do not account for job title or experience.

| Joining year | 2017 | 2018 | 2019 | 2020 | 2021 | 2022 | 2023 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Employee records | 10 | 23 | 29 | 29 | 27 | 23 | 20 |

The most common joining years were 2019 and 2020. The workbook does not include exit dates, so these counts alone cannot establish workforce growth.

## Rebuild the reports

Run the following commands from the repository root in a Python environment.

```sh
python -m pip install pandas openpyxl xlsxwriter matplotlib seaborn
python Hr-data-analysis/process_data.py
```

[The script](Hr-data-analysis/process_data.py) reads the first sheet of `HR_Data_Visualization.xlsx` by default. To supply a different workbook, set `HR_INPUT_XLSX` to its path and use the same column names on the first sheet.

Running the script overwrites the dashboard workbook, [hr_data.json](Hr-data-analysis/hr_data.json), `data.js` and the [chart images](Hr-data-analysis/charts/) in the project folder. Keep a separate copy of any workbook you want to preserve.

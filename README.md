# Road Accidents Analysis in Bulgaria

## Project Overview

This project presents an exploratory and statistical analysis of road traffic accidents in Bulgaria using official open government data.

The project was developed as part of a research internship at the Institute of Information and Communication Technologies, Bulgarian Academy of Sciences (IICT-BAS).

## Dataset

- Source: Bulgarian Open Data Portal (https://data.egov.bg/)
- Data provider: Ministry of Interior
- Number of records: 81,424
- Original number of features: 19
- Period covered: January 2024 – May 2026
- Download date: December 9, 2026
- Dataset license: CC0

## Technologies Used

- Python
- Pandas
- Matplotlib
- Jupyter Notebook

## Analysis Methodology

1. Data loading and exploration
2. Data quality assessment
3. Data cleaning and preprocessing
4. Descriptive statistics
5. Temporal analysis
6. Regional analysis
7. Accident type and severity analysis
8. Correlation analysis
9. Interpretation and conclusions

## Key Findings

- Total recorded accidents: 81,424
- Total fatalities: 1,069
- Total injured persons: 19,542
- Total recorded participants: 148,735
- Month with the most accidents: July 2025
- Day with the most accidents: Friday
- Peak hour: 17:00–18:00
- Region with the most recorded accidents: Sofia
- Accidents involving casualties: 19.14%
- Correlation between participants and injured persons: 0.407

## Project Files

- `Road_Accidents_Analysis.ipynb` – complete analysis, visualizations and conclusions.
- `road_accidents.csv` – original dataset.

## How to Run

1. Download or clone this repository.
2. Install the required Python libraries:

   pip install pandas matplotlib notebook

3. Open Road_Accidents_Analysis.ipynb in Jupyter Notebook.
4. Run all cells.

## Limitations

The dataset contains missing values in several features. Additionally, 40 identical records were retained because no unique accident identifier was available.

The data for 2026 covers only part of the year. Regional accident counts are not adjusted for traffic volume, and correlations do not imply causation.

## Author

Georgi Marev

Research Internship – IICT-BAS, 2026

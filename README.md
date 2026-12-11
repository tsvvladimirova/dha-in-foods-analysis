# DHA in Foods: A Comparative Analysis of the Richest Dietary Sources

## Project Overview

This project presents an exploratory analysis of docosahexaenoic acid (DHA) content in foods using two independent national food composition databases: the Norwegian Food Composition Table and New Zealand's FOODfiles 2024.

The analysis explores the distribution and variation of DHA across different food categories, examines data quality and metadata, and identifies foods with the highest recorded DHA content in each dataset.

## Research Question

How does DHA content vary across food categories in two national food composition databases, and which foods have the highest recorded DHA concentrations in each dataset?

## Data Sources

The analysis uses two independent national food composition databases.

### Norway – Norwegian Food Composition Table (Matvaretabellen)

Published by the Norwegian Food Safety Authority (Mattilsynet).

The project uses the following original JSON data files accessed through the official API:

- [Foods dataset (foods.json)](https://www.matvaretabellen.no/api/en/foods.json)
- [Food groups dataset (food-groups.json)](https://www.matvaretabellen.no/api/en/food-groups.json)
- [Official API documentation](https://www.matvaretabellen.no/en/api/)
- [Official dataset and download page](https://www.mattilsynet.no/en/food-and-beverages/matvaretabellen/download-the-norwegian-food-composition-table)

### New Zealand – FOODfiles 2024

Published by the New Zealand Institute for Plant and Food Research Limited.

The project uses the Unabridged FOODfiles 2024 dataset, specifically the following original files included in the official downloadable package:

- `Unabridged DATA.FT.xlsx`
- `NAME.FT.xlsx`

Official resources:

- [FOODfiles 2024 – official download page](https://www.foodcomposition.co.nz/foodfiles/)
- [New Zealand Food Composition Database 2024 – Data Manual](https://www.foodcomposition.co.nz/downloads/new-zealand-food-composition-database-2024-data-manual.pdf)

Both databases provide food composition information, including DHA content. However, their data structures, food classification systems, and available metadata differ. These differences are considered throughout the comparative analysis.

## Methodology

The project follows a structured data analysis workflow:

1. **Data loading** – importing the original datasets and extracting the relevant DHA records.
2. **Data quality assessment** – examining missing values, zero values, duplicate records, and available metadata.
3. **Data cleaning and transformation** – handling missing DHA values, excluding records outside the defined analytical scope, and standardizing selected food category labels.
4. **Exploratory data analysis (EDA)** – investigating DHA distributions, descriptive statistics, food categories, and differences between the datasets.
5. **Comparative analysis** – comparing DHA content across selected food categories and identifying the foods with the highest recorded DHA values.
6. **Interpretation** – discussing the findings, methodological differences, and limitations of the comparison.

The analysis distinguishes between all analytical records and records with positive DHA values. This distinction is important because both datasets contain a substantial proportion of zero DHA values.

## Key Findings

- Both datasets contain a high proportion of records with zero DHA values.
- The distribution of DHA content is strongly right-skewed in both datasets.
- Norway has higher recorded maximum DHA values than New Zealand in the analyzed food records.
- Fish and seafood products are among the food groups with the highest DHA concentrations.
- Differences in database structure, food classification, and metadata availability affect the comparability of the results.

## Repository Structure

```text
dha-in-foods-analysis/
│
├── DHA_in_Foods_Comparative_Analysis.ipynb
│
├── processed_data/
│   ├── new_zealand_dha.csv
│   └── norway_dha.csv
│
├── src/
│   └── data_loading.py
│
└── README.md
```

## Tools and Technologies

- **Python** – data processing and analysis
- **Jupyter Notebook** – interactive analysis and documentation
- **Pandas** – data manipulation and cleaning
- **NumPy** – numerical operations
- **Matplotlib** – data visualization
- **Seaborn** – statistical data visualization

## How to Run

1. Clone or download this repository.
2. Ensure that Python and Jupyter Notebook are installed.
3. Install the required Python libraries:

   ```bash
   pip install pandas numpy matplotlib seaborn openpyxl
   ```

4. Open `DHA_in_Foods_Comparative_Analysis.ipynb` in Jupyter Notebook or JupyterLab.
5. Run the notebook cells sequentially.

The processed datasets are included in the repository. The original source files are available through the official links provided in the Data Sources section.

## Limitations

This project is a descriptive comparison of DHA content in two national food composition databases. It does not represent a direct comparison of national dietary intake or the complete food supply of either country.

The datasets differ in structure, classification systems, metadata, and available information. Food category harmonization is therefore preliminary and intended to support exploratory comparisons rather than establish exact equivalence between food groups.

Zero DHA values may also have different meanings depending on the database and its associated metadata. These factors are considered when interpreting the results.

## Author

**Tsvetana Vladimirova**

Data Science project developed as part of the Data Engineering and Analytics learning program.

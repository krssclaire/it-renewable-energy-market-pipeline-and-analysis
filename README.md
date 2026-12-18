<h1 align='center'>Renewable Generation and Spot Electricity Prices in Italy</h1>
<h2 align='center'>An End-to-End Data Pipeline and Econometric Analysis</h2>

## 1. Project overview
This project investigates the relationship between renewable electricity generation and wholesale electricity prices in the Italian electricity market.  
It includes the development of a Python-based data processing pipeline designed to collect, clean, transform, integrate and validate electricity market datasets from multiple sources.  
The resulting datasets are used to perform exploratory data analysis and econometric modelling, examining the relationship between renewable generation, electricity prices and market conditions across different technologies and bidding zones.

## 2. Research context and objective
_To what extent is renewable electricity generation associated with wholesale electricity prices in Italy, and how does this relationship vary across market periods, generation technologies and bidding zones?_  

The empirical analysis is structured around three main research questions:  
1. **Temporal stability**: Does the association between renewable generation and Italian wholesale electricity prices vary over time and across market conditions?
2. **Hydropower generation from water reservoir**: Due the role of water storage, the opportunity cost of water and strategic generation decisions, does Hydropower generation from water reservoir plants exhibit a different price relationship from other renewable technologies?
3. **Geographical heterogeneity**: Does the association between renewable generation and wholesale electricity prices vary across Italian bidding zones?

## 3. Data sources
| Source  | Dataset | Information | Time coverage | Granularity | Unit of measurment | Type of aquisition | 
|---------|---------|-------------|---------------|-------------|--------------------|--------------------| 
| [GME](https://www.mercatoelettrico.org/it-it/Home/Esiti/Elettricita/MGP/Esiti) | Electricity prices     | PUN and zonal prices  | 2015/01/01 - 2026/06/30 | 1 hr | €/MWh | Manual download of .xlsx file from portal |
| GME | Electricity demand | National and zonal load | 2015/01/01 - 2026/06/30 | 1 hr | MW | Manual download of .xlsx file from portal |
| [ENTSO-E](https://transparency.entsoe.eu/) | Electricity generation | Generation by technology and bidding zone                |  2015/01/01 - date of download | 1 hr/15 min | MW | API |
| [TERNA](https://dati.terna.it/download-center#/generazione/generazione-attuale)   | Electricity generation | National generation by technology  (for data comparison) |  2021/01/01 - 2026/06/28 | 1 hr/15min  | GW | Manual download of .xlsx file from portal |

## 4. Data engineering and pipeline
[![Architecture diagram of krssclaire/it-renewable-energy-market-pipeline-and-analysis](https://gitdiagram.com/krssclaire/it-renewable-energy-market-pipeline-and-analysis/diagram.png)](https://gitdiagram.com/krssclaire/it-renewable-energy-market-pipeline-and-analysis?utm_source=readme&utm_medium=picture)

## 5. Repository structure
```
it-renewable-energy-marekt-pipeline-and-analysis/
│
├── dataset/
│   ├── clean/
│   │   ├── generation/
|   |   |     ├── IT_CALA-generation.csv
|   |   |     └── ...
│   │   ├── load/
|   |   |     └── load-clean.csv
│   │   ├── prices/
|   |   |   ├── pun-index-clean.csv
|   |   |   └── zonal-prices-clean.csv
│   │   └── it_merged-dataset.csv
|   | 
│   ├── filled/
│   │   ├── IT.csv
│   │   ├── IT_CALA.csv
│   │   └── ...
│   │
│   └── processed/
│       ├── IT.csv
│       ├── IT_CALA.csv
│       └── ...
│
├── scripts/
│   ├── __init__.py
│   ├── build_dataset.py
│   ├── cleaning_utils.py
│   ├── config.py
│   ├── download.py
│   ├── generation_cleaner.py
│   ├── validation.py
│   └── readme.md
│
├── notebooks/
│   ├── 00-0_data-cleaning-eda.ipynb
│   ├── ...
│   ├── 00-3_data-filler.ipynb
│   ├── ...
│   └── 01-1_italy-extended.ipynb
│
├── .gitignore
├── requirements.txt
├── validation-results.txt
└── README.md
```

| Directory | Description | 
|-----------|-------------|
| `dataset/clean` | Cleaned and standardized datasets |
| `dataset/filled` | Datasets after missing data treatment |
| `dataset/processed` | Final analytical datasets |
| `notebooks` | Exploratory analysis and research workflow |
| `scripts` | Reusable Python scripts for data processing and validation |

<!--
## 6. Data  processing and validation

## 7. Analyticial methodology

## 8. Technologies and tools

## 9. Reproducitibility and usage 

## 10. Limitationa and future improvements

## 11. References and Acknowledgements


## Project Structure
```
eu-power-market-comparison/
│
├── dataset/
│   ├── raw/
│   │   ├── entsoe/
│   │   │    └── generation/
│   │   │           ├── IT/
│   │   │           |    ├── IT-2015-generation.csv
│   │   │           |    ├── IT-2016-generation.csv
│   │   │           |    ├── IT-2017-generation.csv
│   │   │           |    ├── IT-2018-generation.csv
│   │   │           |    ├── IT-2019-generation.csv
│   │   │           |    ├── IT-2020-generation.csv
│   │   │           |    ├── IT-2021-generation.csv
│   │   │           |    ├── IT-2022-generation.csv
│   │   │           |    ├── IT-2023-generation.csv
│   │   │           |    ├── IT-2024-generation.csv
│   │   │           |    ├── IT-2025-generation.csv
│   │   │           |    └── IT-2026-generation.csv
│   │   │           ├── IT_CALA/
│   │   │           |    ├── IT_CALA-2021-generation.csv
│   │   │           |    ├── IT_CALA-2022-generation.csv
│   │   │           |    ├── IT_CALA-2023-generation.csv
│   │   │           |    ├── IT_CALA-2024-generation.csv
│   │   │           |    ├── IT_CALA-2025-generation.csv
│   │   │           |    └── IT_CALA-2026-generation.csv
│   │   │           ├── IT_CNOR/
│   │   │           |    ├── IT_CNOR-2015-generation.csv
│   │   │           |    ├── IT_CNOR-2016-generation.csv
│   │   │           |    ├── IT_CNOR-2017-generation.csv
│   │   │           |    ├── IT_CNOR-2018-generation.csv
│   │   │           |    ├── IT_CNOR-2019-generation.csv
│   │   │           |    ├── IT_CNOR-2020-generation.csv
│   │   │           |    ├── IT_CNOR-2021-generation.csv
│   │   │           |    ├── IT_CNOR-2022-generation.csv
│   │   │           |    ├── IT_CNOR-2023-generation.csv
│   │   │           |    ├── IT_CNOR-2024-generation.csv
│   │   │           |    ├── IT_CNOR-2025-generation.csv
│   │   │           |    └── IT_CNOR-2026-generation.csv
│   │   │           ├── IT_CSUD/
│   │   │           |    ├── IT_CSUD-2015-generation.csv
│   │   │           |    ├── IT_CSUD-2016-generation.csv
│   │   │           |    ├── IT_CSUD-2017-generation.csv
│   │   │           |    ├── IT_CSUD-2018-generation.csv
│   │   │           |    ├── IT_CSUD-2019-generation.csv
│   │   │           |    ├── IT_CSUD-2020-generation.csv
│   │   │           |    ├── IT_CSUD-2021-generation.csv
│   │   │           |    ├── IT_CSUD-2022-generation.csv
│   │   │           |    ├── IT_CSUD-2023-generation.csv
│   │   │           |    ├── IT_CSUD-2024-generation.csv
│   │   │           |    ├── IT_CSUD-2025-generation.csv
│   │   │           |    └── IT_CSUD-2026-generation.csv
│   │   │           ├── IT_NORD/
│   │   │           |    ├── IT_NORD-2015-generation.csv
│   │   │           |    ├── IT_NORD-2016-generation.csv
│   │   │           |    ├── IT_NORD-2017-generation.csv
│   │   │           |    ├── IT_NORD-2018-generation.csv
│   │   │           |    ├── IT_NORD-2019-generation.csv
│   │   │           |    ├── IT_NORD-2020-generation.csv
│   │   │           |    ├── IT_NORD-2021-generation.csv
│   │   │           |    ├── IT_NORD-2022-generation.csv
│   │   │           |    ├── IT_NORD-2023-generation.csv
│   │   │           |    ├── IT_NORD-2024-generation.csv
│   │   │           |    ├── IT_NORD-2025-generation.csv
│   │   │           |    └── IT_NORD-2026-generation.csv
│   │   │           ├── IT_SUD/
│   │   │           |    ├── IT_SUD-2015-generation.csv
│   │   │           |    ├── IT_SUD-2016-generation.csv
│   │   │           |    ├── IT_SUD-2017-generation.csv
│   │   │           |    ├── IT_SUD-2018-generation.csv
│   │   │           |    ├── IT_SUD-2019-generation.csv
│   │   │           |    ├── IT_SUD-2020-generation.csv
│   │   │           |    ├── IT_SUD-2021-generation.csv
│   │   │           |    ├── IT_SUD-2022-generation.csv
│   │   │           |    ├── IT_SUD-2023-generation.csv
│   │   │           |    ├── IT_SUD-2024-generation.csv
│   │   │           |    ├── IT_SUD-2025-generation.csv
│   │   │           |    └── IT_SUD-2026-generation.csv
│   │   │           ├── IT_SARD/
│   │   │           |    ├── IT_SARD-2015-generation.csv
│   │   │           |    ├── IT_SARD-2016-generation.csv
│   │   │           |    ├── IT_SARD-2017-generation.csv
│   │   │           |    ├── IT_SARD-2018-generation.csv
│   │   │           |    ├── IT_SARD-2019-generation.csv
│   │   │           |    ├── IT_SARD-2020-generation.csv
│   │   │           |    ├── IT_SARD-2021-generation.csv
│   │   │           |    ├── IT_SARD-2022-generation.csv
│   │   │           |    ├── IT_SARD-2023-generation.csv
│   │   │           |    ├── IT_SARD-2024-generation.csv
│   │   │           |    ├── IT_SARD-2025-generation.csv
│   │   │           |    └── IT_SARD-2026-generation.csv
│   │   │           └── IT_SICI/
│   │   │                ├── IT_SICI-2015-generation.csv
│   │   │                ├── IT_SICI-2016-generation.csv
│   │   │                ├── IT_SICI-2017-generation.csv
│   │   │                ├── IT_SICI-2018-generation.csv
│   │   │                ├── IT_SICI-2019-generation.csv
│   │   │                ├── IT_SICI-2020-generation.csv
│   │   │                ├── IT_SICI-2021-generation.csv
│   │   │                ├── IT_SICI-2022-generation.csv
│   │   │                ├── IT_SICI-2023-generation.csv
│   │   │                ├── IT_SICI-2024-generation.csv
│   │   │                ├── IT_SICI-2025-generation.csv
│   │   │                └── IT_SICI-2026-generation.csv
│   │   ├── gme/
│   │   |    ├── load/
│   │   |    │      ├── GME-load-2015.xlsx
│   │   |    │      ├── GME-load-2016.xlsx
│   │   |    │      ├── GME-load-2017.xlsx
│   │   |    │      ├── GME-load-2018.xlsx
│   │   |    │      ├── GME-load-2019.xlsx
│   │   |    │      ├── GME-load-2020.xlsx
│   │   |    │      ├── GME-load-2021.xlsx
│   │   |    │      ├── GME-load-2022.xlsx
│   │   |    │      ├── GME-load-2023.xlsx
│   │   |    │      ├── GME-load-2024.xlsx
│   │   |    │      ├── GME-load-2025.xlsx
│   │   |    │      └── GME-load-2026.xlsx
│   │   |    └── prices/
│   │   |           ├── PUN/
│   │   |           |     ├── GME-PUNi-2015.xlsx
│   │   |           |     ├── GME-PUNi-2016.xlsx
│   │   |           |     ├── GME-PUNi-2017.xlsx
│   │   |           |     ├── GME-PUNi-2018.xlsx
│   │   |           |     ├── GME-PUNi-2019.xlsx
│   │   |           |     ├── GME-PUNi-2020.xlsx
│   │   |           |     ├── GME-PUNi-2021.xlsx
│   │   |           |     ├── GME-PUNi-2022.xlsx
│   │   |           |     ├── GME-PUNi-2023.xlsx
│   │   |           |     ├── GME-PUNi-2024.xlsx
│   │   |           |     ├── GME-PUNi-2025.xlsx
│   │   |           |     └── GME-PUNi-2026.xlsx
│   │   |           └──  PZ/
│   │   |                 ├── GME-PZ-2015.xlsx
│   │   |                 ├── GME-PZ-2016.xlsx
│   │   |                 ├── GME-PZ-2017.xlsx
│   │   |                 ├── GME-PZ-2018.xlsx
│   │   |                 ├── GME-PZ-2019.xlsx
│   │   |                 ├── GME-PZ-2020.xlsx
│   │   |                 ├── GME-PZ-2021.xlsx
│   │   |                 ├── GME-PZ-2022.xlsx
│   │   |                 ├── GME-PZ-2023.xlsx
│   │   |                 ├── GME-PZ-2024.xlsx
│   │   |                 ├── GME-PZ-2025.xlsx
│   │   |                 └── GME-PZ-2026.xlsx
|   |   └── terna/
|   |         └── generation
|   |                 └── TERNA-generation-test.xlsx
│   ├── clean/
│   │   ├── generation/
|   |   |     ├── IT_CALA-generation.csv
|   |   |     ├── IT_CNOR-generation.csv
|   |   |     ├── IT_CSUD-generation.csv
|   |   |     ├── IT_NORD-generation.csv
|   |   |     ├── IT_SARD-generation.csv
|   |   |     ├── IT_SICI-generation.csv
|   |   |     ├── IT_SUD-generation.csv
|   |   |     └── IT-generation.csv
│   │   ├── load/
|   |   |     └── load-clean.csv
│   │   ├── prices/
|   |   |   ├── pun-index-clean.csv
|   |   |   └── zonal-prices-clean.csv
│   │   └── it_merged-dataset.csv
|   | 
│   ├── filled/
│   │   └── IT.csv
│   │
│   └── processed/
│       └── IT.csv
│
├── scripts/
│   ├── __init__.py
│   ├── build_dataset.py
│   ├── cleaning_utils.py
│   ├── config.py
│   ├── download.py
│   ├── generation_cleaner.py
│   ├── validation.py
│   └── readme.md
│
├── notebooks/
│   ├── 00-0_data-cleaning-eda.ipynb
│   ├── 00-1_prices-cleaner.ipynb
│   ├── 00-2_load-cleaner.ipynb
│   ├── 00-3_data-filler.ipynb
│   ├── 01-0_italy.ipynb
│   ├── 01-1_italy-extended.ipynb
│   └── ...
│
└── README.md
```

-->
# The `/scripts` folder
This is a collection of the scripts used for downloading data, data cleaning, validation and merge process.
Scripts name and order execution are described as follows.

| N°| Scripts plan             | Status      | Desciption / Functionality |
|---|--------------------------|-------------|----------------------------|
| 1 | `config.py`              | complete    | Edit downloader and generation data cleaner parameters
| 2 | `download.py`            | complete    | Download raw data from ENTSO-E Transparency Platform through API
| X | `cleaning_utils.py`      | deprecated* | [Contained general function useful for data cleaning]
| X | `prices_cleaner.py`      | deprecated* | [This script has been substituted by ipynb file]
| X | `load_cleaner.py`        | deprecated* | [This script has been substituted by ipynb file]
| 3 | `generation_cleaner.py`  | complete    | Clean ENTSO generation datasets
| 4 | `validation.py`          | complete    | Checks the single dataset validity for the next step
| 5 | `build_dataset.py`       | complete    | Checks all dataset for merging and merge them

> Note: deprecated Python scripts marked by (*) have been deprecated following to the decision of usnig GME sources for load and prices variables, due to the more complete and quality data.
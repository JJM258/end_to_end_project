# Lisbon Airbnb Data Science & Machine Learning Project - End To End Project

## Overview

An end-to-end data integration, engineering and machine learning project focused on the Lisbon Airbnb market, developed using Databricks and Apache Spark.

The project covers the complete data pipeline, from raw data extraction and ingestion to data cleaning, transformation, feature engineering, exploratory data analysis and machine learning model development.

Multiple datasets are integrated to investigate the relationship between Airbnb listing characteristics, location, pricing, availability, neighbourhoods and residential rental prices across Lisbon.

The main objective is to transform raw datasets from different sources into structured, reliable and analysis-ready data, allowing for meaningful insights into the Lisbon short-term rental market and the development of predictive machine learning models.

## Project Structure

### data - folder containing the original raw datasets

The `data` folder contains most of the original datasets required for the project.

Due to GitHub's file-size restrictions, the larger datasets are hosted externally on Google Drive.

**Download the larger datasets here:** [Google Drive – Lisbon Airbnb Datasets](https://drive.google.com/drive/folders/1SvHW7Tpvw6cz53LsRf7D_IrTNzES2e1S?usp=sharing)

The project combines the following datasets:

- **Airbnb Listings:** Information about individual Airbnb properties, including prices, property types, accommodation capacity, host information and amenities.
- **Airbnb Calendar:** Listing availability, booking dates and daily prices.
- **Airbnb Reviews:** Guest reviews and review dates.
- **Neighbourhood Data:** Information about Lisbon neighbourhoods.
- **Geographic Data:** Geographic coordinates and neighbourhood boundaries.
- **Annual Median Rent:** Annual residential rental price statistics.
- **Quarterly Median Rent:** Quarterly residential rental price statistics.

### 1 - Data Ingestion.ipynb

Extract and load the original datasets into Databricks.

- Read the original CSV, JSON and GeoJSON files.
- Inspect the structure, columns and data types of the raw datasets.
- Identify initial data quality issues.
- Load the original datasets into Databricks Unity Catalog.
- Create raw tables for subsequent cleaning and transformation.

### 2 - Data Cleaning.ipynb

Clean and prepare the raw datasets to ensure consistency and reliability.

- Remove duplicate records and unnecessary columns.
- Handle null values and empty strings.
- Correct inconsistent neighbourhood names and formatting.
- Standardise data types and column names.
- Clean numerical and categorical variables.
- Handle malformed values and inconsistent records.
- Prepare the datasets for integration and further analysis.

### 3 - Feature Engineering.ipynb

Transform the cleaned datasets and create additional features for analysis and machine learning.

- Integrate relevant datasets using appropriate identifiers and neighbourhood information.
- Extract and standardise Airbnb listing attributes.
- Convert prices, bathrooms, accommodation capacity and other variables into appropriate numerical formats.
- Extract amenities and create individual amenity indicators.
- Calculate geographical distances between listings and Lisbon city centre.
- Integrate neighbourhood-level rental price statistics.
- Create additional analytical features, including price transformations and property characteristics.
- Generate a consolidated listing features table for further analysis and machine learning.

### 4 - Data Analysis.ipynb

Perform exploratory data analysis to identify patterns, relationships and trends within the Lisbon Airbnb market.

The analysis focuses on:

- Airbnb listing distribution across Lisbon neighbourhoods.
- Price distribution and differences between property types.
- Relationship between accommodation capacity and listing prices.
- Influence of amenities and property characteristics on pricing.
- Host characteristics and listing performance.
- Geographical distribution and distance from Lisbon city centre.
- Relationship between location and Airbnb prices.
- Comparison of Airbnb listing prices with residential rental price statistics.
- Identification of neighbourhood-level patterns and market trends.

### 5 - ML Model and Evaluation Metrics.ipynb

Develop and evaluate machine learning models using the engineered Airbnb listing features.

- Prepare the dataset for machine learning.
- Select relevant features for predictive modelling.
- Define the target variable.
- Split the data into training and testing datasets.
- Train and evaluate machine learning models.
- Compare model performance using appropriate evaluation metrics.
- Analyse prediction errors and model performance.
- Assess the effectiveness of the models in predicting Airbnb listing prices.

## Technological Requirements

- **Apache Spark / PySpark** - Distributed data processing and transformation.
- **Databricks** - Development environment for data engineering, ETL pipeline execution and machine learning.
- **Unity Catalog** - Data organisation, storage and management using catalogs, schemas and volumes.
- **Python** - Data manipulation, analysis, feature engineering and machine learning.
- **SQL** - Data querying, validation and transformation.
- **GitHub** - Version control and project documentation.
- **Google Drive** - Hosting and distribution of larger datasets.

## How to Run (Recommended Option 1)

### Option 1 - Run the project directly in Databricks

1. Create a catalog called `end_to_end_catalog` in Databricks Unity Catalog.
2. Create a schema called `end_to_end_schema`.
3. Create a volume called `end_to_end_project_data`.
4. Download the datasets available in the GitHub `data` folder.
5. Download the remaining larger datasets using the Google Drive link provided above.
6. Upload all the original datasets into the following Unity Catalog Volume:

   `/Volumes/end_to_end_catalog/end_to_end_schema/end_to_end_project_data/`

7. Open Databricks Workspace and import or create the five project notebooks.
8. Run the notebooks in the correct order:

   1. `1 - Data Ingestion.ipynb`
   2. `2 - Data Cleaning.ipynb`
   3. `3 - Feature Engineering.ipynb`
   4. `4 - Data Analysis.ipynb`
   5. `5 - ML Model and Evaluation Metrics.ipynb`

9. Ensure that each notebook completes successfully before proceeding to the next stage.
10. Once the pipeline has finished, the resulting cleaned and transformed tables will be available in Unity Catalog for further analysis and machine learning.

### Option 2 - Connect the GitHub repository to Databricks

1. Open Databricks and click your user profile icon.
2. Navigate to **Settings**.
3. Under **User**, select **Linked accounts**.
4. Open **Git integration** and connect your personal GitHub account.
5. Open this GitHub repository and copy its HTTPS repository URL.
6. In Databricks Workspace, select **Create → Git folder**.
7. Select GitHub as the Git provider and paste the repository URL.
8. Select the appropriate branch (usually `main`) and create the Git folder.
9. Open the imported notebooks and configure the required Unity Catalog Volume.
10. Download the larger datasets from the Google Drive link and combine them with the datasets available in the GitHub `data` folder.
11. Upload all datasets into the Unity Catalog Volume.
12. Run the five notebooks in the order specified in Option 1.

**Note:** Connecting the repository to Databricks automatically imports the notebooks and files stored in GitHub, but it does not automatically download the externally hosted datasets. These must be downloaded separately and uploaded into the Unity Catalog Volume.

## Data Sources

The project combines publicly available Airbnb, geographic and residential rental market datasets.

- **Inside Airbnb:** Airbnb listing, calendar and review datasets.
  https://insideairbnb.com/get-the-data/

- **Instituto Nacional de Estatística (INE):** Portuguese residential rental price statistics.
  https://www.ine.pt/

- **Lisbon Open Data:** Geographic and neighbourhood information.
  https://dados.cm-lisboa.pt/

## Author

**JJM258**

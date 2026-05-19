# California Housing Data Analysis

This project performs an exploratory data analysis (EDA) on the California Housing dataset using Python, Pandas, Seaborn, and data profiling techniques. The analysis focuses on understanding how factors such as ocean proximity, median income, housing age, and room distribution influence housing prices in California. The dataset is based on the 1990 California Census data and provides valuable insights into housing trends and property valuation.

The project demonstrates the complete data analysis workflow including data cleaning, preprocessing, handling missing values, visualization, and automated report generation. Various techniques such as forward fill, backward fill, interpolation, and null value detection are used to prepare the dataset for analysis. Visualizations are created to identify patterns, distributions, and relationships between housing attributes and median house values.

## Features

* Exploratory Data Analysis (EDA) on California Housing Dataset
* Missing value detection and handling
* Data cleaning and preprocessing
* Feature transformation and datatype conversion
* Data visualization using Seaborn and Matplotlib
* Analysis of housing prices based on ocean proximity
* Income and housing value relationship analysis
* Automated profiling report generation using ydata-profiling
* Statistical insights and distribution analysis

## Technologies Used

* Python
* Pandas
* NumPy
* Seaborn
* Matplotlib
* ydata-profiling
* Jupyter Notebook / Google Colab

## Dataset Information

The dataset contains housing-related information such as:

* Longitude
* Latitude
* Housing Median Age
* Total Rooms
* Total Bedrooms
* Population
* Households
* Median Income
* Median House Value
* Ocean Proximity

The dataset is derived from the 1990 California Census Data and was featured in the research paper:

> *Sparse Spatial Autoregressions (1997)*

## Project Workflow

### 1. Data Loading

* Import dataset using Pandas
* Inspect structure and data types

### 2. Data Cleaning

* Detect missing values
* Handle null values using:

  * `dropna()`
  * Forward Fill
  * Backward Fill
  * Interpolation

### 3. Data Preprocessing

* Convert categorical columns
* Remove unnecessary columns
* Prepare data for visualization

### 4. Data Visualization

* Univariate analysis
* Bivariate analysis
* Distribution plots
* Scatter plots
* Count plots

### 5. Automated Report Generation

* Generate detailed profiling report using `ydata-profiling`
* Export report as an HTML file

## Visualizations Included

* Median house value distribution
* Housing price variation with housing age
* Ocean proximity vs house pricing
* Median income analysis
* Count and scatter plots for feature relationships

## Key Insights

* Median income has a strong influence on house prices
* Ocean proximity significantly impacts property valuation
* Housing age and location contribute to pricing patterns
* Proper handling of missing values improves analysis quality

## How to Run

### Install Dependencies

```bash id="4d9r1x"
pip install pandas numpy seaborn matplotlib ydata-profiling
```

### Run the Project

```bash id="g7m2qw"
python californiahousing.py
```

## Output

The project generates:

* Visual data analysis plots
* Cleaned and processed dataset
* Automated HTML profiling report (`housing.html`)

## Future Improvements

* Add machine learning models for price prediction
* Implement correlation heatmaps
* Build an interactive dashboard using Streamlit
* Add geospatial visualization using Folium or Plotly
* Perform advanced statistical analysis

## Learning Outcomes

This project provides hands-on experience with:

* Data preprocessing and cleaning
* Exploratory Data Analysis (EDA)
* Statistical visualization
* Handling missing data
* Automated reporting tools
* Real-world housing market analysis using Python

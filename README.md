# Platform-Economics-and-Local-Market-Analysis-Using-Airnb-Listing-Data

Overview

This repository contains an applied analysis of listing level data from Airbnb, a two-sided platform connecting property hosts with travelers. The project examines how local market density, room type, and host characteristics relate to listing price across ten major global cities. The analysis includes currency standardization, outlier treatment, market density measurement, exploratory data analysis, and a regression model used to explain listing price.

The project was developed as an independent research exercise to build applied skills in platform economics, data analysis, and empirical marketing research, and to demonstrate an applied research direction for potential graduate research alignment.

Author

Rida Mustafa
Bachelor of Business Administration, Banking and Finance

Dataset

Name: Airbnb Listings and Reviews
Source: Kaggle, https://www.kaggle.com/datasets/toufikbhm/airbnb-listings-and-reviews
Coverage: Over 250,000 listings across ten major global cities, including Paris, New York, Sydney, Rome, Rio de Janeiro, Istanbul, Mexico City, Bangkok, Cape Town, and Hong Kong
Size: 279,712 listings across 33 columns in the original listings file

The dataset includes host information, price, room type, location at the neighborhood, district, and city level, listing capacity, minimum nights, and review scores, along with a separate file of historical reviews.

Project Structure

notebook: Contains the full Google Colab notebook with all data cleaning, currency conversion, exploratory analysis, market density calculation, feature engineering, and regression modeling steps, along with markdown explanations before each step.

report: Contains a written report summarizing the methodology, findings, and conclusions of the project in a format suitable for academic or professional review.

Methodology

The analysis followed these main steps.


Loaded the listings dataset directly into Google Colab using the Kaggle API.
Reviewed the data dictionary and identified that price was recorded in each country's local currency rather than a standardized currency.
Converted all prices to United States Dollars using approximate exchange rates mapped to each city's local currency.
Removed listings with zero price and applied a 99th percentile price cap within each city to address extreme outliers.
Calculated local market density by counting the number of listings within each neighborhood, and grouped listings into four density groups based on their density percentile rank within their own city.
Analyzed the relationship between local market density and price, both overall and separately by room type.
Examined pricing differences between single listing hosts and multiple listing hosts.
Built a linear regression model using neighborhood density, room type, host type, city, and basic listing characteristics to explain listing price.
Evaluated model performance and examined regression coefficients to identify the most influential predictors of price.


Key Findings

Neighborhood level market density shows a non-linear relationship with price. Average price rises from low to medium-high density neighborhoods before declining in the most saturated, highest density neighborhoods, a pattern that held consistently across the two largest room type categories.

Single listing hosts price their properties higher on average than multiple listing hosts in raw comparison, though this difference becomes small once city and room type are accounted for in a regression model.

A linear regression model explained approximately 38 percent of the variation in listing price. City and room type emerged as the strongest individual predictors, while neighborhood density and host type showed only a small independent relationship with price once city and room type were accounted for.

Tools Used

Python
Pandas
NumPy
Matplotlib
Seaborn
Scikit-learn
Google Colab
Kaggle API

How to Run


Open the notebook in Google Colab.
Generate a Kaggle API token from your Kaggle account settings and download the kaggle.json file.
Run the setup cells in the notebook, which will prompt you to upload the kaggle.json file and will then download and extract the dataset automatically.
Run the remaining cells in order, from currency conversion through regression modeling.


Limitations

This analysis relies on approximate current exchange rates to convert local currency prices to United States Dollars, since the dataset does not specify an exact collection date. This approach is reasonable for relative comparison across cities but introduces uncertainty for currencies that have experienced significant depreciation over time, most notably the Turkish Lira, meaning results involving Istanbul should be interpreted with caution. The regression model used is a baseline linear model and does not incorporate listing quality signals such as review scores, amenities, or photographs, all of which are known to meaningfully influence price on platforms of this kind. Results should be interpreted as an exploratory analysis rather than a definitive assessment of platform pricing dynamics.

Contact

For questions regarding this project, please contact Rida Mustafa.

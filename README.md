# Real Estate Price Prediction
This project uses machine learning regression techniques to predict residential listing prices using property characteristics and geographic information. The analysis explores which factors contribute most to housing value and compares traditional linear modeling with a nonlinear machine learning approach. 
## Project Overview
This project analyzes real estate listing data to determine whether a home's listing price can be predicted based on its physical characteristics and geographic location. The goal of this analysis was to build predictive models that estimate listing prices while identifying the factors that contribute most to housing value. 
## Interactive Dashboard
An interactive dashboard exploring U.S. real estate data to examine housing prices, property characteristics, and market trends.

[View the USA Real Estate Analysis Dashboard on Tableau Public](https://public.tableau.com/views/USARealEstateAnalysis_17911118754590/Dashboard1?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)
## Business Question
**Can a home's listing price be accurately predicted using its physical characteristics and geographic location?**
## Dataset
- **Source:** Kaggle - USA Real Estate Dataset
- **Original Dataset Size:** 2,226,382 rows x 12 columns
- **Cleaned Dataset Size:** 1,348,364 rows x 9 columns
- **Final Features:** Price, Status, Bedrooms, Bathrooms, Acre Lot, City, State, Zip Code, House Size

The street column was dropped because it was an identifier and too specific geographically. The prev_sold_date column was dropped because it did not support my analysis. The brokered_by column was dropped because it was a broker ID and did not add any extra insights. 
## Data Preparation
Preparation steps performed:
- Reviewed dataset structure and data types
- Identified and handled missing values
- Removed unnecessary columns: street, prev_sold_date, brokered_by
- Investigated and handled outliers:
 - Unrealistic bedroom and bathroom counts
 - Extreme acreage values
 - Abnormally high listing prices
- Removed properties with acreage greater than 65 acres
- Converted zip code data type to string 
## Exploratory Data Analysis (EDA)
Visualizations created:
**Correlation Heatmap**
Findings:
- House size and bathrooms had a moderate positive correlation to price.
- Bedrooms had a weaker positive correlation to price.
- Acre lot had little to no correlation to price.
- House size showed the strongest positive relationship with price **(r = 0.47)**.
**House Size vs Price Scatter Plot**
Findings:
- House size and price demonstrate a positive relationship.
- Larger homes generally tend to have a higher listing price.
- The considerable variation in price among homes with similar square footage indicates that house size alone does not determine listing price.

Based on the results from the scatter plot, the relationship between house size and price is not linear.
**Price Distribution by Property Status**
Findings:
- Examined the differences in pricing patterns between the for sale and sold property statuses.
- Both property statuses showed similar pricing distributions, with for sale having more variation.
**City and State Price Analysis**
Findings:
- Both geographic analyses highlighted the ten states and cities with the greatest price variation.
- State price analysis indicates that the Virgin Islands had the most price variation.
- City price analysis indicates that Bal Harbour had the most price variation.
- Listing price showed significant variation by state and city, suggesting that location contributes to housing price
## Modeling Approach 
Two regression models were developed to evaluate predictive performance. Linear Regression was used as a baseline model to evaluate the relationship between property characteristics and listing price from a linear perspective. Random Forest Regression was then implemented to capture more complex nonlinear patterns within the data. 
## Predictive Analysis
Two regression models were created:
**1. Linear Regression (Baseline Model)**
Performance:
|**Metric**|**Score**|
|----------|--------:|
|MAE|$307,094|
|RMSE|$834,151|
|R2|0.307|
**2. Random Forest Regression**
Performance:
|**Metric**|**Score**|
|----------|--------:|
|MAE|$217,255|
|RMSE|$734,991|
|R2|0.462|
**Model Comparison**
The Random Forest Regression outperformed the Linear Regression by:
- Increasing the R-squared from 0.307 to 0.462
- Reducing MAE by approximately 29% 

Linear Regression was able to explain approximately 30.7% of the variation in listing prices, while Random Forest explained approximately 46.2%. These findings suggest that nonlinear machine learning methods, such as Random Forest Regression, better capture the complex relationships that influence real estate pricing.

The Random Forest model identified the strongest predictors of listing price:
|**Feature**|**Importance**|
|-----------|-------------:|
|House Size|33.2%|
|Bathrooms|24.8%|
|Acre Lot|17.9%|
|California Location|8.6%|
|Bedrooms|4.8%|
## Key Findings
- House size was the strongest predictor of listing price.
- Bathroom count contributed more to listing price than bedroom count.
- Geographic location has significantly influenced pricing patterns.
- Random Forest captured relationships that the Linear Regression missed.
- Based on the results of both regression models, additional features, like neighborhood characteristics, property condition, and market trends, could improve future predictions. 
## Tools Used
- Visual Studio Code
- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
## Future Improvements
Potential improvements:
- Add neighborhood characteristics 
- Include market trend data
- Test additional models: 
 - Gradient Boosting
 - XGBoost
 - LightGBM
- Perform hyperparameter tuning
- Perform cross-validation to evaluate model robustness
## Conclusion
This analysis demonstrated that machine learning models can be used to estimate real estate listing prices based on property characteristics and location. Random Forest Regression outperformed the baseline Linear Regression model, indicating that nonlinear methods better capture the complexity of housing prices. However, incorporating additional market and neighborhood-level features could further improve prediction accuracy.

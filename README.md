# Car Sales Dashboard \w PowerBI, DAX

## Project Background

This PowerBi Dashboard provides a unified view of automotive sales, customer preferences, dealer performance, and market trends. Built on real-world car sales data, the dashboard helps stakeholders track sales growth, understand customer behaviors, evaluate dealer efficiency, and monitor industry patterns over time. The goal is to deliver actionable insights that support data-driven decision-making for boosting revenue, customer retention, and market competitiveness.


![Demo](Images/Demo-Video.gif)

## Key Insights and Recommendations Focused On:

### 1. Sales Insights

- Insights:

    - Sales growth vs. previous year and current YTD progress.

    - Average price monitoring to track pricing strategy effectiveness.

    - Sales contribution by company, region, and body type.

- Recommendations:

    - Focus marketing on high-growth regions.

    - Optimize pricing strategies where YoY decline is visible.

    - Leverage strong-selling car companies for promotions.

### 2. Car Insights

- Insights:

    - Max cars sold monthly and unique car models available.

    - Body style, color, and transmission preferences across demographics.

    - Market share by company and best-selling luxury car brands.

- Recommendations:

    - Expand stock in popular body styles (SUVs, Sedans).

    - Adjust production mix toward customer-preferred colors and transmissions.

    - Capitalize on luxury segment demand for higher margins.

### 3. Dealer Performance

- Insights:

    - Top dealers by sales, units sold, and luxury car performance.

    - Average monthly dealer sales trends.

    - Dealer market share and sales efficiency.

- Recommendations:

    - Recognize top-performing dealers with incentives.

    - Provide support to underperforming dealers to boost sales.

    - Replicate best practices of high-margin dealers across regions.

### 4. Customer Analysis

- Insights:

    - Total customers YTD, repeat buyers %, and churned customers.

    - Gender-based preferences in body style, color, and transmission.

    - Customer growth over time and dealership popularity.

- Recommendations:

    - Build retention programs targeting churned customer segments.

    - Personalize offers by gender and income groups.

    - Strengthen partnerships with the most preferred dealerships.

### 5. Trend Analysis

- Insights:

    - Monthly and seasonal sales trends.

    - Regional and company-specific sales fluctuations.

    - Transmission preference trends and price evolution.

- Recommendations:

    - Use seasonal peaks to plan inventory and campaigns.

    - Monitor pricing trends to stay competitive.

    - Track rising demand for transmission types and align supply accordingly.

<details>

  [Link to PowerBI Dashboard](/Birmingham%20Housing%20Dashboard.pbix)

</details>


## Data Structure & Initial Checks
The dataset used in this project was taken from Kaggle and contains detailed car information with customer and retailer information in the US. This Dataset contains the below columns:

![Table Image](/Images/Tables.png)

**Before starting the analysis**, the dataset was carefully cleaned and prepared to ensure accuracy and consistency. The following steps were carried out:

1. Handling Missing Values

    - Checked for missing values in critical fields such as Price, Customer Name, Dealer Name, and Date.

    - Imputed missing Annual Income values with the median income.

    - Removed rows where both Car_id and Customer Key were missing (as they are identifiers).

2. Standardizing Categorical Values

    - Corrected inconsistent spellings (e.g., "SUV", "Suv", "suv" → standardized to "SUV").

    - Normalized Color values (e.g., "Blk" → "Black", "Wht" → "White").

    - Cleaned dealer names by trimming spaces and removing duplicates caused by case differences.

3. Date Table & Formatting

    - Converted the Date column into proper date format.

    - Created a separate Date dimension table with Year, Month, YearMonth for time-based analysis.

    - Ensured relationship integrity between car_data[Date] and Date[Date].

4. Removing Duplicates

    - Dropped duplicate records based on Car_id, Customer Key, and Date.

    - Verified uniqueness of transactions at the combination of Car_id + Customer Key.

5. Creating Derived Columns

    - Added Price per Unit for consistency checks.

    - Created Customer Key as a surrogate key when multiple Customer Name variations existed.

6. Outlier Treatment

    - Identified outliers in Price and Annual Income using interquartile range (IQR).

    - Flagged extremely high car prices (likely data entry errors) for review and either removed or capped them.

7. Data Type Corrections

    - Converted numeric fields (Annual Income, Price) into proper numeric data types.

    - Verified Customer Key and Car_id as integers, not text.

    - Ensured Dealer Name and Company were stored as text.





## Executive Summary

### Performance Dashboard | Overview
The dashboard reveals that overall car sales have experienced strong year-over-year growth, with total revenue reaching $371M and unit sales surpassing 13K in 2023, driven primarily by higher volumes despite a slight dip in average prices. SUVs and Hatchbacks emerged as the most preferred body styles, reflecting customer demand for versatility and affordability, while luxury brands such as Chevrolet and Mercedes-Benz continue to dominate the premium segment. Dealer performance analysis highlights a concentration of sales among top dealers, with leading performers achieving both high unit sales and higher-than-average transaction values. On the customer side, the base expanded by over 30%, though churn rates increased, and repeat buyer percentages declined, pointing to potential loyalty challenges. Trend analysis further emphasizes strong seasonality, with sales peaking in the final quarter and steady growth in automatic transmission and SUV demand, underscoring shifting market preferences.

![Dashboard](/Images/Performance%20Overview.png)

#### 1. Overall Sales Growth

- Total sales reached $371M in 2023, reflecting a 23.59% YoY increase compared to 2022.

- This indicates strong revenue momentum driven by higher unit sales.

#### 2. Average Price Trends

- The average car price stands at $27.99K, showing a slight decline of 0.79% YoY.

- Suggests that growth is driven more by volume of sales rather than price appreciation.

#### 3. Cars Sold YTD

- A total of 13K cars sold in 2023, which is a 24.57% YoY increase.

- Strong unit sales highlight improving market demand.

#### 4. Customer Loyalty Challenge

- Repeat Buyers % dropped by 7.85% YoY, signaling a need for better loyalty programs or after-sales engagement.

#### 5. Monthly Sales Trend

- Sales show steady growth across the year, peaking notably in August, November, and December, suggesting seasonal buying patterns and possibly promotional/holiday influences.

#### 6. Regional Performance

- Austin leads with $65M sales, followed by Janesville and Scottsdale.

- Highlights regional hotspots where dealer performance and customer demand are strongest.

#### 7. Body Style Preferences

- SUVs (26.9%) and Hatchbacks (22.3%) dominate, followed by Sedans (19.9%).

- Indicates strong demand for practical and family-oriented vehicles.

#### 8. Transmission Preferences

- Manual cars (52.35%) slightly outperform Automatic cars (47.65%).

- Market is still balanced, but trending toward convenience-driven automatic transmission.

#### 9. Top Performing Companies

- Chevrolet ($27M), Ford ($25M), and Dodge ($25M) dominate sales.

- Luxury/premium brands like Mercedes-Benz ($19M) and Lexus ($15M) show steady contribution but remain behind volume-driven brands.

#### Insight

The Performance Dashboard highlights a growing market with strong sales volume and revenue growth. SUVs continue to drive demand, while competitive pricing boosts unit sales but slightly lowers average prices. Regional leaders like Austin and Janesville are fueling growth, while customer retention emerges as a challenge. Market share remains concentrated among Chevrolet, Ford, and Dodge, reinforcing their dominance.


### Car Insights Dashboard | Insights

This page provides a detailed analysis of cars sold, highlighting pricing trends, popular models, body styles, and brand performance. It explores customer preferences by gender, market share by company, and demand patterns across luxury and non-luxury segments to understand which vehicles drive the market.

![Dashboard](/Images/Cars%20Insights.png)

#### 1. Monthly Car Sales Performance

- The highest cars sold in a single month reached 2K units, consistent with last year (no YoY change).

- Sales are seasonal, peaking in October–December, suggesting year-end promotions and demand spikes.

#### 2. Unique Car Models

- 154 unique models were sold in 2023, unchanged from last year.

- This indicates a stable product variety, though no major diversification occurred.

#### 3. Overall Car Sales Growth

- 13K cars sold YTD, up 24.57% YoY, reflecting stronger customer demand despite stable model availability.

#### 4. Highest-Priced Car Sales

- The most expensive car sold in 2023 was $86K, slightly lower (-0.23% YoY) than last year’s top sale, showing that premium segment demand is steady but not growing.

#### 5. Average Car Price by Company

- Cadillac, Saab, and Lexus command the highest average prices, positioning them in the luxury segment.

- Brands like Audi, Jaguar, and Porsche have lower averages, indicating competitive pricing strategies or more affordable models.

#### 6. Body Style Sales Trends

- SUVs dominate with 28.1% market share, followed by Hatchbacks (23.35%) and Sedans (18.66%).

- SUVs show consistent monthly growth, reinforcing them as the most in-demand body type.

#### 7. Gender-Based Preferences

- Males prefer SUVs and Hatchbacks, while females lean toward Sedans and Passenger cars.

- Color preference shows Pale White is most popular across genders, followed by Black and Red.

- These insights highlight how design and aesthetics play a key role in customer decision-making.

#### 8. Market Share by Company

- Chevrolet leads (7.87%), followed by Dodge (7.16%) and Ford (6.68%).

- The market is highly fragmented, with several companies holding 2–5% share each.

#### 9. Luxury Car Segment

- Chevrolet leads in luxury cars sold (1,043 units), followed by Mercedes-Benz (714) and Toyota (593).

- Audi, despite being a luxury brand, lags behind with only 259 cars sold — showing opportunity for improvement.

#### Insight

The Car Insights Dashboard highlights a growing and diverse car market, with SUVs and Hatchbacks driving the majority of sales. Luxury pricing remains steady, while market leaders like Chevrolet, Dodge, and Ford dominate overall share. Gender and color preferences reveal opportunities for targeted marketing strategies, while seasonal sales peaks suggest the need for strategic inventory planning.


### Dealer Performance Dashboard | Insights

The Dealer Performance Dashboard provides a detailed view of how dealerships contribute to overall sales, highlighting top performers, sales distribution, and market share. It helps identify high-performing dealers, track luxury car sales, and compare average sales per dealer across regions.

![Dashboard](/Images/Dealer%20Performance.png)


#### 1. Top Dealer Sales:

- The highest-performing dealer generated $21M in sales, showing strong dominance in the market.

- This is supported by the 25% YoY growth, reflecting consistent dealer-driven expansion.

#### 2. Sales Distribution Across Dealers:

- A wide gap is visible between top dealers like Rabun Used Car Sales, Tri-State Mack, and Progressive Shippers versus smaller dealerships, highlighting market concentration.

#### 3. Luxury Segment Leaders:

- Rabun Used Car Sales leads the luxury segment with 730 units sold, followed closely by Tri-State Mack and Scrivener.

- This shows that a handful of dealers dominate the premium car market.

#### 4. Average Sales Per Dealer:

- On average, each dealer sold around $13.26M, indicating strong dealer efficiency overall.

#### 5. Market Share by Car Dealers:

- Market share is fragmented, with the top few dealers holding ~5–6% each, while the rest are spread thinly across smaller percentages.

- This suggests competition is spread across many players, but a few control significant influence.

#### 6. Monthly Sales Trend by Dealer:

- Peaks in October and December indicate seasonal demand, possibly linked to year-end promotions and festive periods.

#### 7. Dealer Performance Matrix (Sales vs Volume vs Avg Price):

- Some dealers achieve high sales with fewer but higher-priced cars, while others focus on volume-driven strategies.

- This dual strategy reveals both luxury-focused and budget-focused dealerships coexisting in the market.

#### Insights
Dealer performance is on an upward trajectory with strong YoY growth, though the market remains competitive and fragmented. Leaders in luxury cars are setting the pace, but seasonal patterns and volume strategies highlight opportunities for mid-tier dealers to expand market share.



### Customer Analysis Dashboard | Insights
The Customer Analysis Dashboard provides a detailed view of customer demographics, preferences, loyalty, and buying behavior. It helps understand who the customers are, what they prefer, how much they spend, and how these patterns evolve over time.

![Dashboard](/Images/Customer%20Analysis.png)

#### 1. Customer Base Growth

- Total customers YTD reached 3K, marking a +30.59% growth compared to the previous year.

- Despite growth, churned customers increased to 384, showing a 19% rise vs PY, highlighting a retention challenge.

#### 2. Loyalty & Retention

- Repeat Buyers % dropped to 0.62, down by 7.85% vs PY, suggesting fewer customers are returning.

- This indicates a need for stronger loyalty programs or after-sales engagement.

#### 3. Demographics

- Males dominate the customer base (63.3%) compared to females (36.7%).

- Male customers also have a significantly higher average spend ($0.29M vs $0.08M for females), reflecting stronger purchasing power.

#### 4. Preferences

- Body Style Preference: Males strongly prefer SUVs (2.9K) and Hatchbacks (2.4K), while females lean toward Sedans and Passenger models.

- Transmission Preference: Auto transmission dominates (5.4K male vs 1.6K female), showing a clear customer inclination toward convenience.

- Color Preference: Pale White is the most popular (4.9K), followed by Black (3.4K), with Red trailing behind.

#### 5. Dealerships & Demand

- The most popular dealership among customers is Rabun Used Car Sales (730 customers), closely followed by Progressive Shippers and Tri-State Mack.

- Most In-Demand Car Models include Silhouette, Prizm, Diamante, and Passat — highlighting a balanced mix of luxury and economy models.

#### 6. Customer Growth Over Time

- Growth trend shows steady improvement, with noticeable spikes in August and December, likely influenced by seasonal promotions or year-end sales.


#### Insight
Customer acquisition is strong, but loyalty and retention remain weak. Males drive the majority of purchases with higher spending power and preference for SUVs and Auto transmission. Dealerships like Rabun Used Car Sales dominate, while specific models like Silhouette and Prizm are in high demand. Strengthening repeat buyer engagement and addressing churn should be a priority.


### Trend Analysis Dashboard | Insights

The Trend Analysis Dashboard tracks key sales dynamics over time, highlighting seasonal patterns, regional differences, pricing trends, and shifts in consumer preferences. It helps identify when and where demand peaks, providing insights into growth opportunities and operational planning.

![Dashboard](/Images/Trend%20Analysis.png)

#### 1. Monthly Sales Trend

- Sales steadily increased through the year, peaking in September (51M) and December (54M), suggesting strong end-of-quarter and holiday season boosts.

- Lowest activity occurred in January–February (12–13M), consistent with seasonal slowdowns post-holiday.

#### 2. Average Price Trend (YoY)

- Prices fluctuated between 26.9K and 28.6K, with slight dips in July (27.6K) and September (28.1K) before stabilizing toward year-end.

- Indicates competitive pricing adjustments during high-volume months.

#### 3. Regional Sales Trend

- Austin and Janesville consistently outperform other regions, each hitting 9M+ in peak months.

- Smaller markets like Pasco and Middletown show modest but steady growth, highlighting potential for targeted expansion.

#### 4. Top 5 Companies Sales Trend

- Chevrolet, Ford, and Dodge are market leaders, showing strong sales spikes in May and October.

- Mercedes-B and Oldsmobile show steadier, moderate growth, suggesting consistent but niche appeal.

#### 5. Transmission Preference Trend

- Auto transmission dominates, with steady growth throughout the year, peaking at 1005 units in December.

- Manual transmission remains significantly lower, confirming a long-term market shift toward automatic cars.

#### 6. Cars Sold Over Time

- Sales volumes grew consistently, peaking at 1,921 cars in December.

- The sharp spikes in September (1,830) and December reinforce seasonal buying patterns linked to promotions and year-end deals.

#### Insight

The trends confirm seasonal sales peaks (September & December), regional dominance by Austin and Janesville, and a clear customer shift toward automatic cars. Chevrolet, Ford, and Dodge lead in sales momentum, while pricing stability indicates controlled competition. Businesses should leverage these insights to time promotions, strengthen inventory in high-demand regions, and expand automatic transmission offerings.


## Recommendations

#### 1. Expand SUV and Hatchback Inventory

- Sales and customer analysis show SUVs (28%) and Hatchbacks (23%) dominate body style preferences.

- Dealers should prioritize stocking these models to meet consistent demand and boost revenue.

#### 2. Target Regional Growth Hotspots

- Cities like Austin, Janesville, and Scottsdale are top-performing regions.

- Focus marketing campaigns, dealer support, and promotional offers in these areas to maximize ROI.

#### 3. Improve Customer Retention

- Repeat buyers % YTD dropped (-7.85%), and churned customers increased.

- Introduce loyalty programs, trade-in offers, or referral discounts to strengthen retention and reduce churn.

#### 4. Leverage Luxury Car Momentum

- Brands like Chevrolet, Mercedes-Benz, and Toyota lead luxury sales.

- Position premium financing plans and exclusive dealer offers to attract high-income buyers.

#### 5. Encourage Auto Transmission Sales

- Auto transmission dominates (52%), with a strong upward trend.

- Standardize dealer promotions around automatic variants, as they align with customer preferences.

#### 6. Dealer Performance Optimization

- Top dealers (e.g., Rabun Used Car Sales) significantly outperform others in sales and luxury car offerings.

- Share best practices across the network, provide performance-based incentives, and invest in underperforming dealers to balance sales distribution.

#### 7. Stabilize Pricing Strategy

- Average car price shows slight YoY decline (-0.79%) despite sales growth.

- Reassess pricing strategies to avoid margin erosion — bundle offers (insurance, service) rather than cutting base price.

#### 8. Plan for Seasonal Demand

- Sales trend analysis reveals spikes in September–December.

- Ramp up inventory, staffing, and dealer promotions ahead of these months to capture peak demand.
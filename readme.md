# Zomato Exploratory Data Analysis

This project performs an Exploratory Data Analysis (EDA) on the Zomato dataset to identify patterns in restaurant distribution, customer ratings, and service availability.

---

## Project Objectives
* Merge restaurant data with geographical country codes.
* Identify top countries and cities by transaction volume.
* Analyze the relationship between numerical ratings and descriptive rating text.
* Map the availability of online delivery services across different regions.

---

## Analysis Workflow

### 1. Data Cleaning and Preparation
* **Null Value Analysis:** Used a Seaborn heatmap to visualize missing data patterns.
* **Data Integration:** Performed a left join between the primary restaurant dataset and a country-code lookup table.



### 2. Market Distribution
* **Top Countries:** India represents the largest segment of the dataset, followed by the United States and the United Kingdom.
* **Top Cities:** Identified the top 5 cities by restaurant density using pie chart distributions.

### 3. Rating Analysis
* **Distribution:** Most ratings fall between 2.5 and 3.9. 
* **Zero Ratings:** A significant number of records are "Not Rated" (0.0), which represents the highest count in the rating distribution.



### 4. Service and Cuisine Trends
* **Online Delivery:** Primarily available in India and the UAE.
* **Top Cuisines:** Calculated the top 10 most common cuisines offered across the platform.

---

## Technical Stack
* **Language:** Python
* **Libraries:** Pandas, NumPy, Matplotlib, Seaborn

---

## Key Observations
* Zomato's highest transaction volume is concentrated in India.
* There is a direct correlation between specific rating ranges and "Rating Color" designations (e.g., 4.5+ as "Dark Green").
* Most transactions occur in specific currencies like INR, USD, and GBP.
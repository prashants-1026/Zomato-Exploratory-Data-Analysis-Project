# Zomato Data Analysis Project

An exploratory data analysis (EDA) project in Python that studies a Zomato restaurant dataset: restaurant categories, customer votes, ratings, online ordering, table booking and approximate cost for two people.

## Overview

The project uses pandas to prepare and summarize the data, and Matplotlib and Seaborn to visualize patterns. It answers ten questions about votes, ratings, cost and service availability across restaurant types.

**Objectives**

- Inspect the dataset structure and summary statistics
- Prepare the rating and column names for analysis
- Check for missing values and duplicate records
- Compare restaurant types by votes, count, average rating and estimated cost
- Explore ratings against votes and online-ordering availability

## Dataset

The CSV contains **148 rows and 7 columns**, with one row per restaurant record.

| Field | Meaning |
|---|---|
| `Restaurant Name` | Name of the restaurant |
| `Online_Order` | Whether online ordering is available (Yes/No) |
| `Book_Table` | Whether table booking is available (Yes/No) |
| `Rate` | Rating in x/5 format |
| `Votes` | Number of customer votes |
| `Approx_Cost(For Two People)` | Approximate cost for two people |
| `Listed_In(Type)` | Restaurant category (Buffet, Cafes, Dining, other) |

## Tools & Technologies

- **Python**
- **Jupyter Notebook**
- **Pandas** and **NumPy** for data handling
- **Matplotlib** and **Seaborn** for visualization

## Project Steps

1. **Load the data** into a pandas DataFrame and inspect it with `head()`, `shape`, `info()` and `describe()`.
2. **Convert ratings to numbers:** the `Rate` column was text like `4.1/5`, so the value before the slash was converted to a float.
3. **Standardize column names:** converted them to lowercase and renamed the cost column to `approx_cost`.
4. **Check data quality:** no missing values and no duplicate rows were found.
5. **Run exploratory analysis:** grouped summaries and charts for ten questions (listed below).
6. **Summarize the insights** and conclusion.

## Analysis & Results

| # | Question | Result |
|---|---|---|
| 1 | Total votes by restaurant type | Dining: 20,363, other: 9,367, Cafes: 6,434, Buffet: 3,028 |
| 2 | Restaurants offering table booking | 8 offer it (5.4%) and 140 do not (94.6%) |
| 3 | Top 5 restaurants by votes | Empire Restaurant (4,884), Meghana Foods (4,401), Onesta (2,556, appears twice), Kabab Magic (1,720) |
| 4 | Relationship between rating and votes | Scatter plot; the report notes a moderate positive correlation of about 0.49 |
| 5 | Average rating by restaurant type | other: 3.91, Buffet: 3.84, Cafes: 3.77, Dining: 3.57 |
| 6 | Most common restaurant type | Dining, with 110 of 148 records (74.3%) |
| 7 | Rating distribution | Mean 3.63, median 3.7, mode 3.8; ratings range from 2.6 to 4.6 |
| 8 | Average cost for two by type | Buffet: 671.43, other: 668.75, Cafes: 545.65, Dining: 357.27 |
| 9 | Ratings with and without online ordering | Average 3.86 with online ordering and 3.49 without |
| 10 | Types with more records lacking online ordering | Dining: 77 without and 33 with online ordering |

## Visualizations

The notebook includes a pie chart (table booking), a horizontal bar chart (top 5 by votes), a scatter plot (rating vs votes), a count plot (restaurant types), a histogram (rating distribution), a box plot (ratings by online ordering) and a heatmap (restaurant type vs online ordering).

<!-- Add your charts: ![Rating distribution](images/rating_distribution.png) -->

## Key Insights

- Dining restaurants make up 74.3% of the dataset and receive the most votes.
- Table booking is uncommon: only 5.4% of records offer it.
- Empire Restaurant and Meghana Foods have the highest vote counts.
- The "other" category has the highest average rating, but it has few records.
- Buffet restaurants have the highest average cost for two.
- Restaurants with online ordering have higher average ratings (3.86 vs 3.49). This shows an association, not that online ordering causes higher ratings.
- Dining has the most restaurants without online ordering.

## Business Takeaways

- Table booking is rare in this sample, so it could be a differentiator for restaurants that add it.
- Online ordering availability goes together with better ratings, so it is worth testing whether it improves customer satisfaction.
- Dining restaurants with no online ordering are the largest group that could be targeted for onboarding.

## Limitations

These results describe the 148 supplied records and should not be generalized to all Zomato restaurants. Some categories, such as "other" and Buffet, have very few records, so their averages should be read carefully.

## Skills Demonstrated

- Data loading, cleaning and type conversion with pandas
- Exploratory data analysis and grouped summaries
- Data visualization with Matplotlib and Seaborn
- Pivot tables and heatmaps
- Interpreting results and stating limitations

## Author

**Prashant S W**

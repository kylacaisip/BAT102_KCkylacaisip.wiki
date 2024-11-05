# Project 6. Types of Discontinued Databases

## Research Aim: 
Propose a classification of discontinued databases to better understand what happens to discontinued resources.

## Research Questions: 

1. How many discontinued databases had a long life-span (more than 10 years), medium life span (10 to 5 years) or short life span (less than 5 years)?

**Hypothesis**: I predict that the life-span of discontinued databases will reflect a Gaussian (normal) distribution. A small number of discontinued databases will have had a long life-span (more than 10 years) and a short life-span (less than 5 years), while most of the discontinued databases will have had a medium life-span (5 to 10 years).

**Methods**: Compare the year when a database was first accessible to the year the database was last available. 

**Potential visualizations**: Pie or bar chart

2. What is the most common error messages for databases discontinued more than 10 years ago, more than 5 years ago, or in the past 5 years?

**Hypothesis**: I predict that the most common error messages for databases discontinued more than 10 years ago, more than 5 years ago, and in the past 5 years are "Can't be reached", "Not found", and "Unavailable message", respectively. 

**Methods**: Check the unavailable messages for each continued database listed in the dataset and record the most common message shown for each time group (10 years ago, more than 5 years ago, or in the past 5 years).

**Potential visualizations**: Pie or bar chart

3. How many discontinued databases were very popular and had a high number of citations (more than 100 citations), a medium range number of citations (100 to 10 citations), low citation number (less than 10 citations), and no citations?

**Hypothesis**: I predict that a large number of the discontinued databases listed in the dataset either had a low citation number (less than 10) or no citations at all and that only a small number of these discontinued databases had a high (more than 100 citations) to medium range (100 to 10) number of citations.

**Methods**: Find patterns of reoccurring or similar number ranges in the "total citations" column in the dataset of discontinued databases.

**Potential visualizations**: Bar graph, histogram in particular

## Dataset Description:

914 entries (1 entry per database). Only includes discontinued databases that are not accessible in 2024.

## Variables included:
- db_id : Unique identifier for the database in JL_DB dataset
- resource_name : Name of the database
- first_publication : Date of the first article publication of the database
- last_accessible_year : Date until which the database was available and archived in the wayback machine
- unavailable_message : Error message displayed when trying to access the database
- total_citations; Total number of citations for the database
- Lifespan: Difference between creation and discontinuation of the database

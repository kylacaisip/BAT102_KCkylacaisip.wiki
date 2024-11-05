## Research Aim: 
Propose a classification of discontinued databases to better understand what happens to discontinued resources.

## Research Questions: 

1. How many discontinued databases had a long life-span (more than 10 years), medium life-span (10 to 5 years) or short life-span (less than 5 years)?

This was calculated by using the "Count Numbers" function in Google Sheets. The list of databases in the dataset are already listed in order by increasing life-span. To find the number of databases with a long life-span, cells G656 to G914 were highlighted. The "Count Numbers" tool recorded that there were 259 total highlighted cells. Hence, 259 databases had long life-spans. This process was repeated for medium and short life-spans to get 364 and 290 databases, respectively. The results of this research question were visualized through a pie chart with three sections, one for each life-span (short, medium, and long). The pie chart makes it easy to see that the data follows a uniform distribution. Each section is evenly split (~1/3 each).

2. What is the most common error messages for databases discontinued more than 10 years ago, more than 5 years ago, or in the past 5 years?

The process for calculating the most common error messages focused more on creating and inputing the equations for each parameter. On a new sheet I made 5 new columns: "Error Message", "Total number of databases", "discontinued >10y", "discontinued >5y", "discontinued <5y". The equations were, "=countifs(Project6_dataset!E$2:E$914,A2)" for "Total number of databases", "=countifs(Project6_dataset!E$2:E$914,A2,Project6_dataset!D$2:D$914,"<2014")" for "discontinued >10y", "=countifs(Project6_dataset!E$2:E$914,A2,Project6_dataset!D$2:D$914,">=2014",Project6_dataset!D$2:D$914,"<=2019")" for "discontinued >5y", and =countifs(Project6_dataset!E$2:E$914,A2,Project6_dataset!D$2:D$914,">2019")" for "discontinued <5y". Results show the most common error message for all three time variables is "Can't be reached". The results for this research question is visualized on a horizontal bar graph with "error message" on the y-axis and "number of databases" on the x-axis.

3. How many discontinued databases were very popular and had a high number of citations (more than 100 citations), a medium range number of citations (100 to 10 citations), low citation number (less than 10 citations), and no citations?

The number of discontinued databases for a high number, medium range number, low number, and no number of citations were found with the following equations: "=countifs(Project6_dataset!F2:F914,">100")" for high, "=countifs(Project6_dataset!F2:F914,">10",Project6_dataset!F2:F914,"<=100")" for medium, "=countifs(Project6_dataset!F2:F914,">0",Project6_dataset!F2:F914,"<=10")" for low, and "=countifs(Project6_dataset!F2:F914,"0")" for no citations. Results were visualized on a pie chart and show that a majority of discontinued databases had a medium number of citations (57%), followed by 26.6% of discontinued databases having a high number of citations. 9.6% of discontinued databases had a low number of citations, and 6.1% had no citations.

## Dataset Description:

914 entries (1 entry per database). Only includes discontinued databases that are not accessible in 2024.

## Variables Included:
- db_id : Unique identifier for the database in JL_DB dataset
- resource_name : Name of the database
- first_publication : Date of the first article publication of the database
- last_accessible_year : Date until which the database was available and archived in the wayback machine
- unavailable_message : Error message displayed when trying to access the database
- total_citations; Total number of citations for the database
- Lifespan: Difference between creation and discontinuation of the database

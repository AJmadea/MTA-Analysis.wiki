# COVID-19 Effect Overall

I expected a severe decrease in ridership within March 2020.  I decided the get data starting from January 2020 to establish somewhat of a normal ridership.  The end point of the data is April 2021, which should help with understanding the recovery from the coronavirus.  Originally, the raw data would be scrapped from the MTA website in total and then the DBSCAN ML algorithm would determine the number of rides for each station for each date.  This would have taken multiple days to complete, since there's easily >3,000,000 rows of raw data in total.  I created a new method called analyze_from_to_piecewise(fromDate, toDate) that scraps the MTA website, analyzes the raw data with DBSCAN, and writes the data to a csv file for data one week at a time.  This method accomplishes this significantly faster due to the reduced rows of data at ~200,000 at a time instead of loading millions of rows into DBSCAN.  The individual files are concatenated together and this is produced:

![COVID-19 effects on number of entries](https://github.com/AJmadea/MTA-Analysis/blob/master/plotlyGraphs/Covid19%20event%20Entries.png)

![COVID-19 Effects on number of exits](https://github.com/AJmadea/MTA-Analysis/blob/master/plotlyGraphs/covid19%20event%20exits.png)

# Stations most affected by COVID19 
The average change before and after covid were calculated from the average of total ridership.  Pre-covid is defined as between 01/01/2020 to 02/29/2020 and post-covid was defined as 03/12/2020 to 03/31/2020.  The total data was partitioned into two datasets: before and after.  The averages were calculated including: the absolute change in ridership and the percent change in ridership.  The top 3 stations with the most negative changes were selected for each category: Entry Change Magnitude, Exit Change Magnitude, Entry % Change, Exit % Change.  The top 10 stations are listed [here](https://github.com/AJmadea/MTA-Analysis/blob/master/data_by_date/top_covid_change.csv)



The top 3 most affected stations were graphed in a scatter plot over three dates.

![COVID-19 effects on stations](https://github.com/AJmadea/MTA-Analysis/blob/master/plotlyGraphs/scatter_plot.gif)
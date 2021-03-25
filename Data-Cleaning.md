# Outlier Detection and Fix
It became clear that there were outliers from looking at the lines graphs.  Some stations, like Journal Square, that typically received a maximum of 10k entries or exits showed double the entries or exits on dates 02/16/2021 and 03/17/2021.  The way the algorithm parses the amount of entries/exits is to calculate the differences of entries and exits for all turnstile SCPS for each given date and station.  See the data collection portion of the wiki for how the algorithm works and a code snippet.

Some stations are prone to random severe drops and sharp recoveries for entries and exits.  This typically occurs at one turnstile SCP.  One SCP for Journal Square shows the entries and exits originally around 20,000 drop to 500 and then proceed above 20,000.  The 500 seems to be the outlier, and this explains the reason for a significant change in entries and exits for the station on certain days.

![Random spikes in a line graph show outliers](https://github.com/AJmadea/MTA-Analysis/blob/master/plotlyGraphs/mta_jsq_path_exits_210213.png)

Why does it show significant change?
The method detects that the outlier as a change in passengers and treats it as such:
19000, 20000, 500, 20100
The method would treat this as two lists and compute the change in entries or exits as 1000+19600.  The severe drop is more likely an error due to the turnstile; it is statistically improbable that the **one** turnstile doubled its use **within a few hours**.  The actual change in passengers should be 1100.

How does this program try to get rid of this problem?
For each given station and date, there is a list of integers that represent the change of passengers.  The standard deviation is calculated on the change of passengers for each given station and date.  A normal standard deviation is typically below 700.  The stations that experience this turnstile error typically have a standard deviation greater than 2000.  If the row meets this requirement, then the largest number in the list of integers is set to 0 to account for the turnstile error.

![No more random spikes appear in the line graph after outlier removal](https://github.com/AJmadea/MTA-Analysis/blob/master/plotlyGraphs/mta_jsq_path_exits_210213_outliers_removed.png)
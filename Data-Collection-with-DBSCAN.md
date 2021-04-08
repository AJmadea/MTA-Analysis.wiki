# Parsing Information by Partitioning Data on Station, Date, and Turnstile Identifiers
Trying to parse information using a non-machine learning algorithm was troublesome.  The raw data was partitioned for each station and date.  Each turnstile was believed to be represented through an SCP value.  Entries and exits are logged cumulatively.  I originally sought to partition a temporary dataframe for one single station, date, and SCP value.  I thought this would give me a list of entries and exits that can be used to find the entries and exits; however, SCP duplicates were found for some of the larger stations.  I tried to find different approach to find a list of entries and exits based off the given data; however, there seems to be no efficient way after careful examination of the data.  This is when I decided to use DBSCAN.

DBSCAN, density based spatial clustering application with noise, is a machine learning algorithm that clusters similar data points based off distance from one another.  DBSCAN searches for data points that are considered to be 'core points'.  DBSCAN categorizes these points based on how many other points are within a certain distance.  This minimum amount of points is the argument min_samples in scikitlearn.  If a point is within a certain distance of a core point or a neighboring point, then it is apart of the same cluster as the core point.  If a point is not within a distance of a neighboring point or a core point, then it is considered an outlier.  The 'certain distance' described here is the argument 'eps' in scikitlearn.  

DBSCAN was used here to group similar turnstiles together to find the daily number of entries and exits.  The method analyze() in the class AnalyzingGroups preforms this function.  First a temporary dataframe was made from partitioning the raw data such that the temporary frame had one station and one date.  The DBSCAN clustered each row with a number in the temporary frame.  Then the program iterates through each label to find the number of entries and exits.  It does skip over outliers (where the label is -1).  The data suggests billions of people are going through the subway system when outliers are not removed.

Without outlier removal:
![Scatter plot of Port Authority data from DBSCAN showing large standard deviation in both x and y directions.](https://github.com/AJmadea/MTA-Analysis/blob/master/plotlyGraphs/dbscan%20results/port%20authority%20data%20quality%20results%20(2).png)

With outlier removal:
![Scatter plot of port authority data from DBSCAN.  Graph shows mean data points with standard deviation.](https://github.com/AJmadea/MTA-Analysis/blob/master/plotlyGraphs/dbscan%20results/port%20authority%20data%20quality%20results%20(1).png)

The daily amount of riders can be easily calculated from the method find_total_rides_per_day in the DataFrameCreation class.  It partitions the input dataframe on date and sums up the entries and exits separately.

An example graph from plotly using DBSCAN results:
![Line graph of entries generated from DBSCAN.  Graph shows from dates 1/9/21 to 4/2/21.  Graph shows a cyclical pattern.](https://github.com/AJmadea/MTA-Analysis/blob/master/plotlyGraphs/dbscan%20results/DBSCAN%20Total%20Entry%20Results%201_9_21%20to%204%202%202021.png)




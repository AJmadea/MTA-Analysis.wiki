The Metro Transit Authority [releases](http://web.mta.info/developers/turnstile.html) data on the subway turnstiles every Saturday.  This project has a few goals: 
1. Detect the most busiest stations for entries or exits.
2. Use Machine Learning Algorithms like K-Means to cluster similar stations together.

The project is currently focused on developing an algorithm to automatically scrape the entries and exit numbers for each station.  Each row consists mostly categorical data, but the most important data is the Station, Entries, Exits, Date, and SCP.  The SCP is a string of numbers that identifies the turnstile.  There are multiple turnstiles in one station; therefore, there are multiple SCPs for each station.
The Metro Transit Authority [releases](http://web.mta.info/developers/turnstile.html) data on the subway turnstiles every Saturday.  This project has a few goals: 

1. Automatically accumulate the number of entries and exits for each station for each date.
2. Validate the total number of rides per date and compare them to the MTA estimated amount [found here](https://new.mta.info/coronavirus/ridership)

The project is currently focused on developing an algorithm to automatically scrape the entries and exit numbers for each station.  Each row consists mostly categorical data, but the most important data is the Station, Entries, Exits, Date, and SCP.  The SCP is a string of numbers that identifies the turnstile.  There are multiple turnstiles in one station; therefore, there are multiple SCPs for each station.
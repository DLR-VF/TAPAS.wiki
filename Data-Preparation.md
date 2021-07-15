# Population

# Location

# Travel Time Matrices 

# Diary Plans
The diaries are taken from the B1 dataset of the Mobilität in Deutschland (MiD, Mobility in Germany) surveys [2008](http://www.mobilitaet-in-deutschland.de/mid2008-publikationen.html) and [2017](http://www.mobilitaet-in-deutschland.de/publikationen2017.html).
The dataset of 2017 contains 960.000 trips reported by 316.000 persons or 156.000 households respectively. 

The diaries are transformed into a suitable TAPAS format and inserted into the database. 
The most important columns are scheme_id (the internal diary id), the start time, duration and the activity.
The usual table name is core.global_episodes but can be changed through the parameter DB_TABLE_EPISODE. 
Additionally, one has to set the string parameter DB_EPISODE_KEY stating the set of diaries (like "default", "MID08", "MID17" or whatever you named your dataset).

The persons in the MiD are clustered into person groups by their attributes like age, gender, car availability, employment/educational status etc.
Additionally, we classify the diaries into groups depending on the choice of activities. 
Given these classes we can calculate for a specific region and day a probability of a person group choosing a diary group.
For example the diaries with trips to work are more prominent during the core weekdays Tuesday to Thursday. 

The way how the persons and diaries are grouped may be subject to change and can be done differently depending on the choice of attributes or even clustering algorithms. 

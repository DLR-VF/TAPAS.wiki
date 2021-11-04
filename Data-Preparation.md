# Spatial reference units
A subdivision of the study area into smaller units is necessary to reflect spatial differences in travel demand. These spatial units are called Traffic Analysis Zones (TAZ). Usually they are homogeneous, for example, containing the same number of households but they can also correspond to administrative boundaries.

# Population
For each TAZ, non-aggregated population data are required. Each person is described by a set of socio-demographic information. A person within a synthetic population for TAPAS is mainly described by age, gender, and a status classification like children under 6 years, pupil, trainee, student, both full time and part time employed, unemployed or retired. In addition, information about available mobility options like owning a driver license or a public transport ticket is required. Household information comprises for example the number of persons, the total household income, a geocoded address, and the number of cars that belong to the household as well as the car features. Such detailed population data are usually not available, but have to be generated on the basis of empirical data and by suitable mathematical methods.

The population data are stored in the tables _core_berlin_households_ and _core_berlin_persons_. It is possible to changed the table names. For this the parameters _DB_TABLE_HOUSEHOLDS_ and _DB_TABLE_PERSONS_ have to be adjusted in the config accordingly.

# Locations
Different activities that take place in specific locations set the population in motion. These locations are point features, which are characterized by their spatial information and further attributes. Data can be obtained from free and commercial data providers, as well as from public authorities, often being necessary to obtain them from different sources. After gathering the data, these have to be combined and harmonized in a TAPAS suitable format (i.e. a PostGIS table) to make possible their use for location choice.

The table's name in the minimal database example is _core_berlin_locations_, although it is possible to changed it through the parameter _DB_TABLE_LOCATION_. Important columns are, for example, _loc_code_ (denotes location type), _loc_coordinate_ (XY coordinates), _loc_capacity_ (capacity constraint) or loc_group_id (group ID). Location types are composed of a main category and two subcategories and can be found in the table _global_location_codes_. Furthermore, the geographic coordinate system used in TAPAS is WGS 84 (EPSG: 4326). A capacity constraint represents the maximal number of workers if the location type is work or users/clients/pupils/… for all other locations. To calculate capacities, data relating area with number of workers and clients/users are available, for instance, at planning engineering offices or in the Trip Generation Handbook. Finally, a group-ID encompasses locations that are located at the same place or are very close. An example of its use is to avoid that in the course of the mode choice an agent chooses the car as mode of transport to go from one store to another inside a shopping center.

Each location is then mapped to an activity type (the mapping takes place through the table _core_berlin_act_2_loc_code_). The same activity type can be carried out in different types of locations. Examples of this are the activity type shopping that includes the location types drugstore, supermarket or toy store, among others, or the location type school, which belongs to the activity types working and education. 

# Matrices 
All matrices in TAPAS are stored row by row in one-dimensional arrays in a single database table. The table name is parameterizable when setting the **DB_TABLE_MATRICES** parameter. It is mandatory that the matices table is inside the core schema set by the **DB_SCHEMA_CORE** parameter.
The minimum setup for such a matrices table would be:

    CREATE TABLE myCoreScheme.myTapasMatrices(
      matrix_name varchar,
      matrix_values int[]
    )

Obviously an Id column and a primary key constraint are recommended.

Suppose a travel time matrix as follows (numbers in parentheses indicate id's of traffic analysis zones):
| O\D | (1) | (2) | (3) | (4) |
|-----|-----|-----|-----|-----|
| (1) | 0   | 2   | 2   | 6   |
| (2) | 3   | 0   | 4   | 1   |
| (3) | 1   | 4   | 0   | 1   |
| (4) | 6   | 1   | 2   | 0   |

In TAPAS such a matrix would look like the following array:
[ 0,2,2,6, 3,0,4,1, 1,4,0,1, 6,1,2,0 ]

Often input data for such a matrix comes in form of a table or as a csv-file with **start**, **end**, **value** columns.
As a table example, consider the following in analogy to the table above:

    CREATE TABLE myInputTravelTimes(
      _start int,
      _end int,
      tt int
    );

The table data content:

    INSERT INTO myInputTravelTimes VALUES
      (1,1,0), (1,2,2), (1,3,2), (1,4,6),
      (2,1,3), (2,2,0), (2,3,4), (2,4,1),
      (3,1,1), (3,2,4), (3,3,0), (3,4,1),
      (4,1,6), (4,2,1), (4,3,2), (4,4,0);

Each tuple represents a row in the table and contains the id of the departure and destination zone as well as the average travel time. Putting this data into a TAPAS matrix is straight forward:

    INSERT INTO myCoreScheme.myTapasMatrices
    SELECT 'myMatrixName', array_agg(tt ORDER BY _start, _end)
    FROM myInputTravelTimes;






# Diary Plans
The diaries are taken from the B1 dataset of the Mobilität in Deutschland (MiD, Mobility in Germany) surveys [2008](http://www.mobilitaet-in-deutschland.de/mid2008-publikationen.html) and [2017](http://www.mobilitaet-in-deutschland.de/publikationen2017.html).
The dataset of 2017 contains 960.000 trips reported by 316.000 persons or 156.000 households respectively. 

The diaries are transformed into a suitable TAPAS format and inserted into the database. 
The most important columns are _scheme_id _(the internal diary id), the start time, duration and the activity.
The usual table name is _core.global_episodes_ but can be changed through the parameter _DB_TABLE_EPISODE_. 
Additionally, one has to set the string parameter _DB_EPISODE_KEY_ stating the set of diaries (like "default", "MID08", "MID17" or whatever you named your dataset).

The persons in the MiD are clustered into person groups by their attributes like age, gender, car availability, employment/educational status etc.
Additionally, we classify the diaries into groups depending on the choice of activities. 
Given these classes we can calculate for a specific region and day a probability of a person group choosing a diary group.
For example the diaries with trips to work are more prominent during the core weekdays Tuesday to Thursday. 

The way how the persons and diaries are grouped may be subject to change and can be done differently depending on the choice of attributes or even clustering algorithms. 

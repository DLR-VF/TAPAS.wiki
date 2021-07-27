# TAPAS Monitor
The TAPAS Monitor is the control center for the TAPAS simulations. There are two main tasks: 
- Show the progress of the simulations and the availability of the simulation servers.
- Insert and starting of new simulations. 

For both tasks a JDBC interface to the postgres server is used. 
The display of the progress and availability of the servers is achieved through repeating SQL queries. 
For each simulation the following entries are displayed:
- simulation key
- description
- file name of the loaded configuration file
- the states r(ready), s(started) and f(finished)
- the current progress in percent and as a quotient
- the elapsed and expected remaining computation time
- start date/time and end date/time
- action button 

| r(eady) |  s(tarted) |  f(inished) |  State |              Action              |
|:--------:|:-:|:-:|:--------:|:--------------------------------:|
| false       | false| false| STANDBY  | Set simulation to READY   |
| true        | false| false| READY    | Set simulation to STANDBY |
| true        | true | false| STARTED  | Set simulation to STANDBY |
| true        | true | true | FINISHED | Delete simulation         |

The table shows that the TAPAS Monitor cannot start a Simulation, but only mark the state of a simulation as _ready_.
In this way the simulation servers know that the simulation is ready to be computed. 
The simulations are processed in a _first come, first serve_ manner. 
Displayed for each daemon are:
- name and ip address
- hash (to see if there are different versions of the simulation servers currently running)
- online status
- cpu load
- number of available cores
- time stamp of last update

## Running the TAPAS ControlCenter (SimulationControl)

The SimulationControl center is a gui tool for managing your simulations and your simulation processes. If not already present it asks for a runtime.csv which contains the db server login information and more. An exemplary file is located in the data/Simulations folder.

Start SimulationControl through

`java -jar TAPAS-<version>-all.jar`

or by declaring the main class 

`java -cp TAPAS-<version>-all.jar de.dlr.ivf.tapas.runtime.client.SimulationControl`





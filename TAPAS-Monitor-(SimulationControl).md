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


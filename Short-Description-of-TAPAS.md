TAPAS (Travel Activity Pattern Simulation) is a microscopic transport demand generation model developed by the Institute of Transport Research at the German Aerospace Center (DLR). It is used to show the effects of demographic development, changing mobility costs or changing offers of mode choices in middle to long term scenarios. 

Starting point of the demand generation in TAPAS is a synthetic population which is a realistic image of the population due to a basis social-economic and demographic person and household attributes. Used person attributes are the usaual characteristics like age, gender, employment status, driver's license and having a seasonal public transport ticket. In the context of a household we consider the availability of a car and for persons and households the financial and time budget. 

In the course of the simulation each person is assigned to a diary plan. The location and mode choice is done for each of the diary's activities. The eligible diaries are based on mobility surveys like the Mobilität in Deutschland (MiD, Mobility in Germany) [2008](http://www.mobilitaet-in-deutschland.de/mid2008-publikationen.html) or [2017](http://www.mobilitaet-in-deutschland.de/publikationen2017.html).

For the mode choice several methods are available like CHAID trees or multinomial logit models. Additional methods are possible to implemement too. 
Considered for the mode choice are mode specific financial and temporal costs.

After the creation of the location time trajectory a plausibility validation is done considering the temporal and financial costs of the location changes. If necessary a reselection of locations, modes and ultimately a diary plan is done. 

The resulting transport demand generation is outputted as trip chains and trips of each individual person together with many attributes like activity, mode, trip time, duration, distance etc. A later aggregation for the trip volume, person kilometers or mode kilometer and many more is possible. 

A broad overview of the input data and the simulation process can be seen in the images in below (unfortunately in German only so far).
[[/images/worddav238811cd0b7efaeaff46282c77c2856a.png]]
[[/images/worddavcc2f19d20da020426d696aa6a4fbf5c9.png]]

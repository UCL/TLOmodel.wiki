Here are some agreed design principles for when constructing a disease module.


# The Process Module Development

* Refer to the [checklist](https://github.com/UCL/TLOmodel/wiki/Checklist-For-Developing-A-Design-Module) for developing a disease module
* The main coding conventions are detailed in [skeleton.py](https://github.com/UCL/TLOmodel/blob/master/src/tlo/methods/skeleton.py) - these are additional conventions that have been agreed that cannot be represented in that file

# Basic Formatting and Management

* Format the file as per skeleton.py

* Follow all the naming conventions set out in skeleton.py

* Put all files that the module needs to run in the resources folder (and pass the resourcefilepath as an argument into the disease module)

* Note that skeleton.py, mockitis.py and chronicsyndrome.py are all examples of this being done.


# Design

* Typically a disease module will be driven by a regular recurring population-level event that will instigate transmission events, progression of disease etc: Call this event 'YourDisease_Poll'
- The first of these events should occur on the first day of the simulation
- This event can occur as regularly as you would like - but code the probabilities of events happening such that you can change this frequency later on.
- Make sure that not all the things are changing on the same date.

* A disease module will typically have a logging event that occurs at regular intervals to produce summary statistics for the population.
- The first of these events should occur on the first day of the simulation


# Interacting with the Demography Module

* Do not kill anyone! (never change the is_alive property in the population.props data frame)
* To kill someone, run the InstantaneousDeath event for that person.

`death = InstantaneousDeath(self.module, person_id, cause='Mockitis')`

`self.sim.schedule_event(death, self.sim.date)`

# Interacting with HealthBurden Module

- Look-up the DALY weight for your disease using get_daly_weight() and store these as a variable (do not hard code)
- The report_daly_values() method will be called every month: report the daly weights for each alive persons during the previous month.


# Interacting with the HealthSystem Module

- All HSI events must be named like: HSI_<Module_Name>_Description_Of_What_Happens_In_The_Event()
- There may be many HSI Events, and some of these may be used by several disease modules. 
- HSI Events do not have to 'owned' by any particular module


# Want to associate a probability of something happening to each person based on their characteristics
*To discuss*
- Method One: Merge from a wide-format frame. To complete
- Method Two: Multi-overlaid Masks. To complete

# Capturing An Acute Episode Ending at a definite time in the Future
*To discuss*
1) code in a start and end stat for last dynsry episode... rather than a current status and just see if  start <= self.sim.date < end is true to get current status
2) code in just an end_date, and at this momment see if self.sim.date > end_date and update status accordingly
3) schedule an event for this person at the right date 'EndDysntryEpisode' which just changes their current status
# TLOModel

## Guidance

* Follow the process outlined in 'implementing a disease module'
  * Have a basic test file to run your code
  * Develop the model incrementally, adding complexity gradually
    * Catch problems early
    * Easier for us to help!
    
* Master should be merged into your branches soon after PRs are merged
  * Notification in the Slack #programming channel
  * Prevents complicated conflicts
  * Keeps your branch up-to-date
   
* Open draft PRs on Github
  * Can use the collaboration tools but indicates work-in-progress

## New utility functions and requests for me

* `tlo.util.transition_states`
  * Takes a single Dataframe column of states and transition probability matrix (Dataframe)
  * Returns a new column with transitioned states
  
* `tlo.util.nested_to_record`
  * A flattened dictionary representation of a Dataframe
  * e.g.
  ```
            Name   Region     Username
	1  Nathaniel  Midwest      nzburke
	2  Elisabeth    South     ewfoster
	3     Briana  Midwest  bclancaster
	4    Estella     West     elpotter
	5     Lamont    South      llwoods
	```
	becomes
	```
	{'First Name_1': 'Nathaniel',
	 'First Name_2': 'Elisabeth',
	 'First Name_3': 'Briana',
	 'First Name_4': 'Estella',
	 'First Name_5': 'Lamont',
	 'Region_1': 'Midwest',
	 'Region_2': 'South',
	 'Region_3': 'Midwest',
	 'Region_4': 'West',
	 'Region_5': 'South',
	 'User Name_1': 'nzburke',
	 'User Name_2': 'ewfoster',
	 'User Name_3': 'bclancaster',
	 'User Name_4': 'elpotter',
	 'User Name_5': 'llwoods'}
	```

  * Can be used for logging
  * Required
  

## Updates to wiki and PR checklists

## Issues outstanding

## Run Management system proposal

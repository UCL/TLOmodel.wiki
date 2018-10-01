Here we will describe how to implement a fictional disease module on the TLO framework. We assume that you've manage to successfully clone the TLOmodel from the Github repository and set up the Python environment as described [here](https://github.com/UCL/TLOmodel). 

## Ensure you have the latest version of the code

There are multiple ways to interact with the git code repository. You can use the command-line tool `git` or the built-in tool available in [PyCharm](https://www.jetbrains.com/pycharm/download/) (free academic license for professional version). There are also several GUI tools (e.g. [SourceTree](https://www.sourcetreeapp.com/)) available.

Pull the latest version of the master branch:

```sh
# go to the where the code respository is located on your machine
cd TLOmodel
# make sure you're on the master branch
git checkout master
# update the master branch
git fetch
```

## Create a new branch to implement our disease module

```sh
git checkout -b tamuri-mockitis
```

## Copy the skeleton template for modules

```sh
cp src/tlo/methods/skeleton.py src/tlo/methods/mockitis.py
```

Edit the src/tlo/methods/mockitis.py file and edit the following lines:

`class Skeleton(Module):` → `class Mockitis(Module):`

and

`class SkeletonEvent(Module):` → `class MockitisEvent(Module):`

## Create a file for testing the new module

```sh
touch tests/test_examplitis.py
```

and add the following:

```python
from tlo import Simulation, Date
from tlo.methods import examplitis

def test_mockitis_simulation():
    sim = Simulation(start_date=Date(2010, 1, 1))
    mockitis_module = mockitis.Mockitis()
    sim.register(mockitis_module)
    sim.make_initial_population(n=500)
    sim.simulate(end_date=Date(2028, 1, 1))
```

## Start modifying the new disease module

Let's set the parameters of the module:

```python
PARAMETERS = {
        'prob_infection': Parameter(Types.REAL, 'Probability that an uninfected individual becomes infected'),
        'prob_cured': Parameter(Types.REAL, 'Probability that an infected individual is cured'),
        'initial_prevalence': Parameter(Types.REAL, 'Prevalence of the disease in the population'),
}
```

Set the properties of the individual this module provides:

```python
﻿    PROPERTIES = {
        'mi_is_infected': Property(Types.BOOL, 'Current status of mockitis'),
        'mi_status': Property(Types.CATEGORICAL, 'Historical status: N=never; T1=type 1; T2=type 2'),
        'mi_date_infected': Property(Types.DATE, 'Date of latest infection'),
        'mi_date_death': Property(Types.DATE, 'Date of death of infected individual'),
        'mi_date_cure': Property(Types.DATE, 'Date an infected individual was cured'),
    }
```




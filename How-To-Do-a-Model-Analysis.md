# Introduction
This document explains how to do a model analysis, from the conception of the model "experiment" to run to the presentation of those results in a graph.

# Pre-Requisites
Your system is set-up correctly if you can achieve the following two things:
* Run all tests from the tip of branch `master` without errors. (If this not achieved, go back to [Installation](https://github.com/UCL/TLOmodel/wiki/Installation)).
* At the command line run `tlo batch-list`. (You should see a list of jobs. If not, go back to [Setting up Azure Batch](https://www.tlomodel.org/azure_batch.html)).

# References
* The class used used to define the experiment is documented here: [Scenario](https://www.tlomodel.org/reference/tlo.scenario.html).
* The documentation for the command line interface tool is here: (?????) 

# An Example Model Analysis

## Motivation
Say we wish to understand how much les jelpconsumables being unavailable reduces health in the population. We could examine this in the model by running the model under three different scenarios:

## Code
The example code is given below and is also found on the branch `hallett/example-analysis` in `src/script/example_analysis/`.

### STEP ONE: Designing The Scenario
The following is how we define a `Scenario` for the analysis described above.

```python
class ImpactOfConsumablesAvailability(BaseScenario):
    def __init__(self):
        super().__init__()
        self.seed = 0
        self.start_date = Date(2010, 1, 1)
        self.end_date = self.start_date + pd.DateOffset(years=5)
        self.pop_size = 10_000 
        self.number_of_draws = 2
        self.runs_per_draw = 2

    def log_configuration(self):
        return {
            'filename': 'impact_of_consumables_availability',
            'directory': './outputs',
            'custom_levels': {
                '*': logging.WARNING,
                'tlo.methods.demography': logging.INFO,
                'tlo.methods.healthburden': logging.INFO,
            }
        }

    def modules(self):
        return fullmodel(resourcefilepath=self.resources)

    def draw_parameters(self, draw_number, rng):
        return {
            'HealthSystem': {
                'cons_availability': ['default', 'all'][draw_number]
                }
        }
```

### STEP TWO: Run the Scenario
We can run this....

LOCALLY using:

```tlo scenario-run src/scripts/analysis_example/scenario_impact_of_consumables_availability.py```

OR on Azure using:

* Committing changes and pushing to GitHub
* Running: ```tlo batch-submit src/scripts/analysis_example/scenario_impact_of_consumables_availability.py```


### STEP THREE: CHECK STATUS AND PICK-UP RESULTS


### STEP FOUR: DO AN ANALYSIS

The code opens the results and produces an informative plot of a key statistic of the model results.


# Extensions

The above describes a very basic work flow. Here are some other things that you can do.

## Create a grid of parameters to explore

## ...







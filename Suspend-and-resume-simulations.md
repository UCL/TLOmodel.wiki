Being able to suspend a simulation and resume running it at a later time can be useful for a variety of reasons. For example, you may only have limited allocated running time on a shared compute facility, so need to suspend the simulation before it is terminated.

TLOmodel allows the suspension of the simulation at a specified date. The program will save the simulation, and all the associated state, to a file and terminate. The saved file can then be used to resume running the simulation at a later date.

## Examples

### Local run

To run a scenario, you use the command `tlo scenario-run` e.g.:

```
tlo scenario-run src/scripts/calibration_analyses/scenarios/long_run_all_diseases.py
```

This particular scenario runs from 2010-01-01 to 2031-01-01. To suspend the simulation run at 2020-06-01, we would provide the `--suspend-date` argument. Note that we have to supply the argument _after_ the path to the scenario file.

```
tlo scenario-run src/scripts/calibration_analyses/scenarios/long_run_all_diseases.py --suspend-date 2020-06-01
```

When the program terminates, there will be two output files: the log file and a file named `suspended_simulation.pickle`. The last line in the log file will be a message like:

```
{"uuid": "8159d34ec0", "date": "2020-06-01T00:00:00", "values": ["Suspending simulation at 2020-06-01 00:00:00 and saving to outputs/long_run_all_diseases-2025-08-26T120743Z/0/0/suspended_simulation.pickle.Note, output file handle will be closed first & no more output logged"]}
```

To resume the running scenario, we supply the argument `--resume-simulation` with the path to the output of the suspended scenario. Note, the argument is added after the path to the scenario.

```
tlo scenario-run src/scripts/calibration_analyses/scenarios/long_run_all_diseases.py --resume-simulation outputs/long_run_all_diseases-2025-08-26T120743Z
```

The simulation will resume running to completion (the simulation `end_date`). At the top of the log file of the resumed run, you will see:

```
{"uuid": "8159d34ec0", "date": "2011-01-01T00:00:00", "values": ["Loading suspended simulation from outputs/long_run_all_diseases-2025-08-26T120743Z/0/0/suspended_simulation.pickle"]}
```

### Azure Batch run

Simulation runs can be submitted to run on Azure Batch (configuration required) using `tlo batch-submit`.

To submit a scenario and have it suspend at a specified date, run the command with the `--suspend-date` argument. Note, the argument is added _after_ the scenario file path.

```
tlo batch-submit src/scripts/calibration_analyses/scenarios/long_run_all_diseases.py --suspend-date 2020-06-01
```

When this command successfully executes, it will print the job identifier. This ID is needed to resume the suspended run, so make note of it!

Imagine the ID of the suspended run is `long_run_all_diseases-2025-08-12T133044Z`

Once the job completed, the output can be downloaded. Each run will have the log files, and also the saved suspended simulation. e.g.

```
% ls -1 long_run_all_diseases-2025-08-12T133044Z/0/0
long_run_all_diseases__2025-08-12T133252.log.gz
stderr.txt.gz
stdout.txt.gz
suspended_simulation.pickle
tlo.methods.contraception.log.gz
tlo.methods.contraception.pickle
tlo.methods.demography.log.gz
etc.
```

Warning: Every run in every draw will have its own suspended simulation file. If you have a large simulation and many runs, this may use significant space.

To resume the run, use the `--resume-simulation` argument and supply the job identifier (_not_ the path to the output).

```
tlo batch-submit src/scripts/calibration_analyses/scenarios/long_run_all_diseases.py --resume-simulation long_run_all_diseases__2025-08-12T133252
```

When the job successfully submits, it will print the job identifier for the resumed run. This will be different to your suspended job run. Once the job completes, the results can be downloaded as normal.


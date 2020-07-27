### Things To Do Before Submitting a Pull Request

NB. If you are not ready to complete all these steps and want help and advice: submit a _Draft Pull Request_

1. Check that all the usual [coding conventions](https://github.com/UCL/TLOmodel/wiki/Notes-on-Conventions-Used-in-Design-of-Disease-Modules) have been used for file names

2. Check that all the usual [coding conventions](https://github.com/UCL/TLOmodel/wiki/Notes-on-Conventions-Used-in-Design-of-Disease-Modules) have been used for location of files

3. Check that extensive comments are made throughout - including:
    * docstrings at the top of each module definition
    * each definition
    * throughout at each piece of logic
    * throughout the pytests
    * throughout the formatting scripts (explaining source of data, purpose of reformatting etc)
    * throughout the analysis scripts (what is being demonstrated and why; similar to a figure legend for each figure that is generated)

4. Check that the latest version of master has been merged into the branch

5. Check that a file 'test_YourModuleName' is included in the pytests that confirms operation of the module:
   * Minimally, one test in which the module is registered, the simulation run, the module used, and at the end checks that datatypes in population.props is unchanged from initiation
   * Further tests that check for the the correct basic logical behaviour of the module

6. Check that the entire set of pytests run (from all the modules in master)

7. Check that the code works with an arbitrarily small population size (any pop_size>0 should work)

8. Check that all logging is imported by `from tlo import logging` (not `import logging`)

9. Check that the formatting of the code is correct (check with flake8)

10. Only include commits that have changed from the master and should be included in the new master (i.e. not other files that have been added or edited in the course of the development of the code). Include comments in the PR to explain what changes have occurred to any ResourceFiles.

11. Check that document is placed in the methods repository on dropbox

12. Explain what this PR represents in the comments.

_**Then submit Pull Request**_

And....

13. Following launching the Pull Request, monitor report from Travis and check that it has found no errors (or fix any errors that are found / add comments for errors that you cannot fix).
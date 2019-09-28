### Things To Do Before Submitting a Pull Request

1. Check that all the usual [coding conventions](https://github.com/UCL/TLOmodel/wiki/Notes-on-Conventions-Used-in-Design-of-Disease-Modules) have been used.

2. Check that files are in all the right places:
    * main module definition in _/src/tlo/methods/_
    * resource files in _/resources/_ [filename prefix 'ResourceFile_']
    * pytest in _/tests/_ [filename prefix 'test_]
    * analysis scripts in _/src/scripts/YourModuleName/_ [and this should expect to be run from '\'] [filename prefix 'analysis_']
    * files used formatting in _/src/scripts/data file processing/_ [filename prefix 'formatting_']

3. Check that extensive comments are made throughout - including:
    * docstrings at the top of each module definition
    * each definition
    * throughout at each piece of logic
    * throughout the pytests
    * throughout the formatting scripts (explaining source of data, purpose of reformatting etc)
    * throughout the analysis scripts (what is being demonstrated and why; similar to a figure legend for each figure that is generated)

4. Check that the latest version of master has been merged into the branch

5. Check that a file test_YourModuleName is included in the pytests that confirms operation of the module:
   * Minimally, one test in which the module is registered, the simulation run, the module used, and at the end checks that datatypes in population.props is unchanged from initiation
   * Further tests that check for the the correct basic logical behaviour of the module

6. Check that the entire set of pytests run (from all the modules in master)

7. Check that the formatting of the code is correct (check with flake8)

8. Only include in the branch the files that have changed. Include comments in the PR to explain what changes have occurred to any ResourceFiles.

9. Check that document is placed in the methods repository on dropbox

10. Explain what this PR represents in the comments.

And....

11. Following launching the Pull Request, monitor report from Travis and check that it has found no errors (or withdraw fix any errors that are found).
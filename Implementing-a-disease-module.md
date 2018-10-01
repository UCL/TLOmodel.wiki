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
git fetch master
```

## Create a new branch where we will implement our disease module

```sh
git checkout -b tamuri-mockitis
```




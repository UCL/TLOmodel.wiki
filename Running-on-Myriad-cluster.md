The commands below should be executed on the login node of the cluster

## Install git-lfs

- Download [latest version](https://github.com/git-lfs/git-lfs/releases/download/v3.6.0/git-lfs-linux-amd64-v3.6.0.tar.gz) for Linux AMD64
	- `wget https://github.com/git-lfs/git-lfs/releases/download/v3.6.0/git-lfs-linux-amd64-v3.6.0.tar.gz`
- Extract
	- `tar xvf git-lfs-linux-amd64-v3.6.0.tar.gz`
- Go into directory
	- `cd git-lfs-3.6.0`
- Make the script executable
	- `chmod +x install.sh`
- Make the directory for local binary installation
	- `mkdir -p ~/.local/bin/`
- This directory needs to be in your path (should already be, but just in case)
	- `export PATH="$HOME/.local/bin:$PATH"`
- Run the installation script
	- `./install.sh --local`
- Check it worked
	- `git-lfs --version`
- _Adapted from [git-lfs-install gist](https://gist.github.com/pourmand1376/bc48a407f781d6decae316a5cfa7d8ab)_


## Create directories

- `mkdir ~/thanzi`
- `mkdir -p ~/Scratch/thanzi/TLOmodel-outputs`
- `cd ~/thanzi`

## Download TLOmodel

- `git clone https://github.com/UCL/TLOmodel.git`
- `cd TLOmodel`
- Check resource files have been downloaded properly (i.e. git-lfs worked)

## Create Python environment and install dependencies

- Load the Python module for the cluster
	- `module load python3/3.11`
- Outside of the TLOmodel source code directory, create the virtual environment
	- `cd ~/thanzi`
	- `python -m venv venv-tlo`
- Activate the virtual environment
	- `source ~/thanzi/venv-tlo/bin/activate`
- Install the TLOmodel requirements
	- `cd ~/thanzi/TLOmodel`
	- `pip install -r requirements/dev.txt`
	- `pip install -e .`
- Check it worked
	- `tlo`
	- (it will be slow)

## Set up a job submission script

Create the following file `submit-scenario.sh` in `~/thanzi`. You have to customise parts of it (lines commented `***`)

```
#!/bin/bash -l

############ JOB CONFIG

# *** Request for the most reasonable minimum you can, up to 72 hours. This specifies 24 hours
#$ -l h_rt=24:0:0

# Request 16GB of memory
#$ -l mem=16G

# *** Personal job name identifier
#$ -N testing_scenario

# *** Put in your username below
#$ -wd /home/<your UCL id>/Scratch/thanzi/TLOmodel-outputs

# *** Setup the job array: 1-(no. of draws * no. of runs) e.g. if 3 draws, 3 runs: 1-9
#$ -t 1-9

############ END OF JOB CONFIG

# Specify number of draws & runs. NOTE: we need minus one because of the way bash loops
let "numberOfDraws = 3 - 1"
let "numberOfRuns = 3 - 1"

# Create the output directory for this draw+run
taskNumber=$SGE_TASK_ID
thisRun=$(for i in $(seq 0 $numberOfDraws); do for j in $(seq 0 $numberOfRuns); do echo "$i $j"; done; done | awk "NR==$taskNumber")
thisRunPath=$(echo $thisRun | tr ' ' '/')
outputDir="$HOME/Scratch/thanzi/TLOmodel-outputs/${JOB_NAME}_${JOB_ID}/${thisRunPath}"
mkdir -p $outputDir

# Load and activate python environment
module load python3/3.11
source ~/thanzi/venv-tlo/bin/activate

cd ~/thanzi/TLOmodel

# *** Run the specified scenario
tlo scenario-run --draw $thisRun --output-dir $outputDir src/scripts/dev/scenarios/playing_22.py
tlo parse-log $outputDir
gzip $outputDir/*.log
```

## Submit the job

```
cd ~/thanzi
qsub submit-scenario.sh
```

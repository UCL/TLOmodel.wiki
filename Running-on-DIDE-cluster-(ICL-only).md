To be able to run model simulations on the DIDE cluster, we first have to set up the model on a filesystem that is visible to the cluster. 
We will the project share to do this.


# Connecting to the project share

You should be on Imperial's network (either Imperial Wi-fi, office, or connected via Zscaler). (For Mac Users: pause Private-Relay to enable this connection.)

On Mac, press command+K and type smb:///projects.dide.ic.ac.uk/Thanzi-La-Onse
****
Here you login using your DIDE username (prefixed with DIDE e.g. DIDE\sbhatia) and password. 

On Windows, you will need to map a network drive to file:///projects.dide.ic.ac.uk/Thanzi-La-Onse
You can choose any letter as the drive name. In the rest of this document, **I will use Q: to refer to the mapped network drive**.
Remember to tick the box to “connect using different credentials” and put your username as dide\<username> and use your DIDE password to connect.

## Debugging

If you get an error in the previous step, the most likely causes are a) you are not connected to Imperial's network, or b) you don't have access to the project drive. To rule out the first issue, ensure that you are connected to Imperial's WiFi (if in office), or to the VPN via zscaler if outside the office. If you suspect you don't have access, then email Chris De La Force and Paul Bunnett to request access.

# Cloning TLO repo

Navigate to the Q: on your machine. First create a directory with your name (e.g. sbhatia) and within that directory, clone the TLO repo.

```
git clone https://github.com/UCL/TLOmodel.git
```

Checkout the branch on which your analysis script is available.

# Access to DIDE HPC

If this is your first time using DIDE HPC, you will probably NOT have access to the cluster. Email Wes (w.hinsley@imperial.ac.uk) to request access before proceeding with the next steps.

# Setting up the virtual environment on Q:

The first time you are running an analysis, create a bat file that sets up the virtual environment. Save it in the TLOmodel directory with any name (e.g. install.bat). 

```
call setGit
call set_python_311_64
python -m venv venv-tlo
call venv-tlo\Scripts\activate
pip install -r requirements/dev.txt
pip install -e .
tlo

```
Then in your browser, navigate to https://mrcdata.dide.ic.ac.uk/hpc/ 

Login with your DIDE username (without using the prefix dide\) and password. 

Click on "submit jobs".

Give the job a name.

Working dir is the directory where you have cloned the repo and saved the above bat file e.g., for me it is \\\projects.dide.ic.ac.uk\Thanzi-La-Onse\sbhatia\TLOmodel


In the field Job(s) to run, give the name of the bat file above e.g. for me it was install.bat.

Press submit.

You can now click on manage jobs and check the status of the submitted job. This page refreshes automatically and only lists jobs that are currently running. If you don't see your job listed here, click on the dropdown above to filter the list to the jobs that have finished/failed/queued etc.

If the job has finished successfully, you will see the output of the command tlo in the output box.

# Running model analysis

The virtual environment set-up needs to happen only once. If the job has run successfully, you can now run your actual analysis. Create a bat file with the following contents and save it in the TLOModel directory.

```
call setGit
call set_python_311_64
call venv-tlo\Scripts\activate

net use Q: \\projects.dide.ic.ac.uk\Thanzi-La-Onse\sbhatia
Q:
cd TLOmodel

tlo scenario-run src/scripts/dev/scenarios/cluster-run.py
```

Replace the last line with the file you wish to use. Now submit your jobs as in the previous step where you can also choose the number of cores. The log files will be written in the usual place in the TLOModel directory; this will also give you an indication of whether the job is running successfully. 







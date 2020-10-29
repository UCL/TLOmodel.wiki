# To run some code:

### Log-in
Type:
`cd .ssh`
`ssh -i ~/.ssh/scratch1_tbh.pem tbhallett@51.132.130.20`

Then enter passphrase.


### Checkout the right branch:

```
cd TLOmodel
git pull
git checkout hiv
```

### Get Python ready:

```
conda activate tlo

# Run the command

python src/scripts/profiling/scale_run.py

# See "How to run TLOmodel and leave it running in the background (allowing you to logout)" below
```


### Setup (Do once only)
NB. Specific to TimH for the moment, pending development of full Azure Batch Run solution:
1. Download your private key from: <//>>
2. Save in ~/.ssh
3. Change permissions of that file: chmod 600 ~/.ssh/scratch1_tbh.pem

Connect to Git
Follow:
https://docs.github.com/en/free-pro-team@latest/github/authenticating-to-github/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent
https://docs.github.com/en/free-pro-team@latest/github/authenticating-to-github/adding-a-new-ssh-key-to-your-github-account

### The content of the README.txt there:

How TLO was setup:

1. Download the lataest Linux installer for Miniconda (Python 3) from https://docs.conda.io/en/latest/miniconda.html
2. chmod +x Miniconda3-latest-Linux-x86_64.sh
3. Run the file: ./Miniconda3-latest-Linux-x86_64.sh
	a. accept the license
	b. accept default installation path
	c. accept running conda init to initialise
4. Log out and log back in.
5. Created an .ssh key using: ssh-keygen -t rsa -C "tbhallett@scratch1"
	Use a passphrase
	This key will be used as a "deploy key" on Github. 
	TLOmodel is a private repo on Github, so we register this key with Github so we can clone 
	the repo without using a specific account.
6. Copy the contents of the `.ssh/id_rsa.pub` file and add to TLOmodel repo (Settings > Deploy keys)
7. Install Git LFS (this was installed already for all users, only noted if new setup)
8. Clone the TLOmodel repo: git clone git@github.com:UCL/TLOmodel.git
9. Create a conda python environment for TLO: conda create -n tlo python=3.6
10. Activate TLO conda environment: conda activate tlo
11. Install TLOmodel:
	cd TLOmodel
	pip install -r requirements/dev.txt
	pip install -e .
12. Check install. Run `pytest` in the TLOmodel directory


How to run TLOmodel:

1. conda activate tlo
2. cd TLOmodel
3. e.g. python src/script/analysis_epi.py

How to run TLOmodel and leave it running in the background (allowing you to logout):

1. conda activate tlo
2. cd TLOmodel
3. nohup python src/scripts/epi/analysis_epi.py > outputs/captured_output.txt 2>&1 &
	- "nohup" protects the program from hangups e.g. logging out of the shell
	- ">" redirects standard output to the file named next
	- "2>&1" redirects both standard output and error to the same file, keep errors if crashes
	- "&" immediately puts the running program in the background, so you get back to prompt
4. it will output the process id. you can type `ps` to see your process running with the process id
4. you can now log out without the program exiting.
5. when you log back in, you can check when process is running using `ps`
	- check log e.g.: tail TLOmodel/outputs/Epi_LogFile__2020-10-15T084352.log
	- if it's not running (and it should be) you can check end of outputs/captured_output.txt for any errors


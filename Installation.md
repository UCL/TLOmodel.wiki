# Installation

This guide is for a completely fresh set up of everything required to start working with 
the TLO project. Whilst we currently only have Windows & Mac setup, Linux steps will be similar.

## Shared steps

### Sign up for a free license for PyCharm (and other IntelliJ products) 

- Navigate to <https://account.jetbrains.com/login> and sign in or create an account,
making sure to click the verify email link
- Once logged in, navigate to <https://www.jetbrains.com/student/> to get a staff/student license,
scrolling down the page to the `Apply Now` button. Most likely using your university email and 
a picture of your university ID card. The process should take a couple of days. In the meantime you
can use the professional version of pycharm as a trial evaluation.
- For those without access to a school account, the PyCharm Community Edition can be used. It can be downloaded from this link (https://www.jetbrains.com/pycharm/download/other.html). Although the community edition has a few limitations, it should suffice for most of the TLOModel requirements. So far, all tests and processes using the community edition have been successful.

### Git & Git-LFS

MacOS users already have `git` installed. Windows users should install [Git for Windows](https://gitforwindows.org/).

Both MacOS and Linux users need to install [Git LFS](https://git-lfs.github.com/) to handle large files in the repository.

## Windows installation

This video walkthrough is out-of-date because it uses older commands. However, it still make be instructive to get TLOmodel running on Windows, as long as the commands are replaced with the latest ones from the [TLOmodel website](https://www.tlomodel.org/getting_started.html).

[Video walkthrough](https://liveuclac-my.sharepoint.com/:v:/g/personal/ucbtaut_ucl_ac_uk/EY5NiZhQdxxPr-lm1PtMHm0Bm8P35SKLPnk-lOQgl-AqKA?e=AJC9Q7) 

## Mac installation

### 1. Install Anaconda

- Navigate to <https://www.anaconda.com/download> and provide your email to activate the download page below. While the model should be able to run on Python 3.6 or higher, the recommended version for Python is 3.11; this will ensure consistency with the entire development team. Based on the operating system you are running, click the download link under the OS of your choice, in this case, Mac OS.  
 
![Download-Now-Anaconda](https://github.com/UCL/TLOmodel/assets/812125/362f2005-1555-4d6d-9f08-0d012138614a)

- Run the installer, clicking continue and accepting as required, using the default settings

### 2. Install and set up PyCharm

- Navigate to (https://www.jetbrains.com/pycharm/download/other.html)
- Click the `Download` button underneath the Professional version 
![Other-Versions-PyCharm](https://github.com/UCL/TLOmodel/assets/812125/05f5d769-3dd1-465c-9e63-2b009391e723)
- Open the image and drag PyCharm into your Applications Folder 
![Pycharm install](images/installation/pycharm_install.png)
- Open PyCharm.app from your Applications folder, accepting the user agreement and clicking 
`Skip Remaining and Set Defaults` ![Pycharm defaults](images/installation/pycharm_defaults.png)
- A License Activation window will open, if you already have a license then enter in your login details
that you created your IntelliJ/PyCharm account with, otherwise click `evaluate for free` 
(You can activate PyCharm later by going to the Menu bar `Help` > `Register`)
![PyCharm activate](images/installation/pycharm_activate.png)

### 3. Set up the TLOmodel in PyCharm

- From the PyCharm welcome page, click `Check out from Version control` and select `git` 
![pycharm vc](images/installation/pycharm_vc.png)
- Select `Log in to Github...` and enter in your GitHub login information 
![github](images/installation/github.png)
- The TLOmodel repository should now be available from the dropdown `URL` input, select it and 
then click on the `clone` button ![TLO repo](images/installation/tlo_repo.png)
- Click Yes on the dialogue box asking if you want to open the TLOmodel directory
- Click the Menu bar `PyCharm` > `Preferences...`
- In the dialogue box navigate to `Project: TLOmodel` > `Project Interpreter` 
![interpreter](images/installation/interpreter.png)
- Click on the settings cog on the right and select `Add...`
- Select `Conda environment` from the left hand panel, and set the Python Version to `3.6` (outdated: Version `3.8` should be used, also the print screens are outdated a bit) (now 3.11 should be used), then click `OK`. ![Add conda env](images/installation/add_condaenv.png)
- In the Preferences window there will be a green circle button that is highlighted, click it
to remove the highlighting and then click `Apply` 
(this will now install packages using pip, not conda). 
![remove conda package manager](images/installation/remove_conda_management.png)
- Still in the Preferences window, navigate to `Tools` > `Python Integrated Tools` 
  - Set the `Package requirements file` to be TLOmodel/requirements.dev.txt by clicking on 
  the folder icon and browsing for the file.  
  - Change the `Default test runner` to `pytest` and click `OK` to close the Preferences window
![Integrated tool setup](images/installation/integrated_tools.png)
- Click on the `Terminal` button at the bottom of the pycharm window and enter in the following text,
hitting the enter key after each line.

    ```bash
    pip install -r requirements/dev.txt
    pip install -e .
    ```
- To build the documentation, run:
    ```bash
    tox -e docs
    ```
### 4. Set up default working directory

- At the top of your PyCharm window, click on `Add Configuration...` 
![Add configuration](images/installation/add_configuration.png)
- Click on the Spanner Icon (Edit Defaults or Edit Templates)
- Select the Python Template from the side menu
- In the Working directory option, click on the folder icon and use this to set it to be the base of the TLOmodel directory and click `Apply`

### 5. Confirm that the setup is correct using the tests

- Still in the `Configuration Window` from the last step
- Click the plus icon to the top left of the Configuration window and select 
`Python tests` > `pytest` ![New pytest configuration](images/installation/new_pytest.png)
- A new configuration will appear ![Empty Pytest config](images/installation/pytest_empty.png)
- Set the Target input by clicking on the folder icon, and select `TLOmodel` > `tests`, 
click the `Open` button  ![Test Directory](images/installation/tests_dir.png)
- Set up default working directory by clicking on the folder icon in the Working directory option,
and use this to set it to be the base of the TLOmodel directory and click `Apply`
- The configuration window should now look something like this, click `OK` 
![Configured pytest](images/installation/pytest_configured.png)
- At the top of the screen, there will now be a configuration, you can click on the green arrow to 
run the tests ![Run pytest](images/installation/run_pytest.png)
- A new run panel will open up and pytest will run for a fair while, after it completes it will
say that all of the tests have passed ![pytest running](images/installation/pytest_running.png)
- You can scroll down the window and the final lines should look something like this 
![pytest complete](images/installation/pytest_complete.png)

### 6. If you have not set up git before

- You can skip this section if you've set up your details in git
- Click on the `Terminal` button as before and enter in the following commands,
replacing your Name and Email but keeping the quotes. Hit enter after each line

    ```bash
    git config --global user.name "Stefan Piatek"
    git config --global user.email "s.piatek@ucl.ac.uk"
    ```

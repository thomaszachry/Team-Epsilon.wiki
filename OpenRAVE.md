####FOR USE WITH UBUNTU 16.04.1
- This script will attempt to download and install all packages and dependencies for and including OpenRAVE.
- This will put all files in a folder called `myOpenRAVE` located in `~/HOME`
- The script will also attempt to write two lines to .bashrc so that OpenRAVE will be available for usage at startup
- Example to run OpenRAVE: `openrave.py --example hanoi`
 

####INSTRUCTIONS: 
1. Download [script.sh] (https://raw.githubusercontent.com/thomaszachry/Team-Epsilon/master/myOpenRAVE/script.sh)
  - or if you have cloned our git repository, open up the Terminal and `cd Team-Epsilon/myOpenRAVE` and skip to **Step 4**
2. Right-click downloaded file, go to "Permissions" tab, check "Allow executing file as program"
3.	Open up the Terminal in the folder containing script.sh
4.	Run  `sudo ./script.sh`
5.	Enter root password and the installation should be automatic
6.	You know OpenRAVE works after everything done if a simulation for tower of hanoi windows popped up


####SIDE NOTES
1. *In case the script doesn't do this automatically, add these two lines in your* **.bashrc** *or* **.zshrc**
  - `export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$(openrave-config --python-dir)/openravepy/_openravepy_`
  - `export PYTHONPATH=$PYTHONPATH:$(openrave-config --python-dir)`


Install CFS
Windows
https://faubox.rrze.uni-erlangen.de/getlink/fi3pCh5UbDoCT33pzuUFkn/openCFS_opt_win_icx_opt_2023_11_6.zip
Assume you installed openCFS to
C:\Users\<me>\openCFS
Then add to in your users environment variables
to Path the value C:\Users\<me>\openCFS\bin
to PYTHONPATH the value C:\Users\<me>\openCFS\share\python
and add the variable
to CFS with value C:\Users\<me>\openCFS\share\python
You need Python installed. Better than Anaconda works the original Python: https://www.python.org/downloads/
Install in cmd via pip install the following modules: numpy, matplotlib, h5py, lxml, Pillow, scipy, vtk
On the terminal on Linux or macOS a Python script can be called like create_mesh.py or python create_mesh.py. 
On Windows always the path seems to be required. So for Windows you need to call python %CFS%\create_mesh.py
macOS
https://faubox.rrze.uni-erlangen.de/getlink/fiTMNNLEyb8YUmQnsqTAqs/openCFS_macOS_arm64_2023_11_8.zip

If there is an error which does not allow mac to install the software then follow the steps below;
1. Go to System Settings -> Privact and Security 
2. scroll down till the heading Security -> open anyways (it is a prompt which has a button to override apple security block on unauthorized application or software installation)
You need libopen installed from https://brew.sh/
Unpack the distribution, e.g. to /Users/<ME>/openCFS 
Edit the hidden file .zshrc and add the following lines (where $HOME has automatically the value /Users/<ME>
export PATH=$PATH:$HOME/openCFS/bin:$HOME/openCFS/share/python
export PYTHONPATH=$PYTHONPATH:$HOME/openCFS/share/python
Linux
Add the following lines to your .bashrc file.
alias ll='ls -lrt'
export CFS_BASE=$HOME/<base of your openCFS instance>
export PATH=$HOME/bin:$CFS_BASE/share/python:$PATH
export PYTHONPATH=$CFS_BASE/share/python
export CFS_SCHEMA_ROOT=$CFS_BASE/share/xml
# make CFS++ console output less verbose
export CFS_QUIET=1
export MKL_NUM_THREADS=2
export OMP_NUM_THREADS=2
export CFS_NUM_THREADS=2

If you have no .profile file, link the .bashrc to .profile via
ln -s .bashrc .profile

Check with the command env whether the variables are set. If not, add the following line to .profile
source .bashrc

Make sure that you have a bin directory in your home folder. If not: mkdir bin
Create a link to the executable via
ln -s $CFS_BASE/bin/cfsbin $HOME/bin/cfs

Test CFS via
cfs --version

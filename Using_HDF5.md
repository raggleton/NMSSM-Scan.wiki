#Step 4: Use The HDF5 Binaries To Make Lots Of Interesting Plots

See example iPython code.

##Python setup
(only needed on **local** machine to make plots etc)

- Highly recommend setting up a virtual environment to allow package installation, without screwing with the rest of your system (if you can use virtualenwrapper to make life even easier)
```
# In the NMSSM-Scan directory:

# without virtualenvwrapper:

virtualenv venv
source venv/bin/activate

# if you want to leave virtual environment:
deactivate

# with virtualenvwrapper
pip install virtualenvwrapper
export WORKON_HOME=~/Envs
source /usr/local/bin/virtualenvwrapper.sh  # NB mine was actually in /opt/local/Library/Frameworks/Python.framework/Versions/2.7/bin/ due to using MacPorts
mkvirtualenv NMSSMScan
workon NMSSMScan
if you want to leave virtual environment:
deactivate
```

If you have to install any other packages, it is wise to add them to the `requirements.txt` file for easy deployment in the future:
```
pip freeze > requirements.txt
```

- Install requisite packages:
```
pip install -r requirements.txt
```

**NOTE**: currently, there is an issue with PyTables not being installed correctly. You may have to manually install some of the packages. (need to fix this)

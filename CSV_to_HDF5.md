#Step 3: Converting CSV Into HDF5 Binary Files

This step requires some additional python libraries that don't come as default on Soolin.
We'll use `miniconda` (or just `conda`) instead to install them, creating an `environment` that is easy to activate, update, and reproduce.
This also makes life super easy when doing the setup for HTCondor jobs.

Would recommend reading through [http://conda.pydata.org/docs/test-drive.html](http://conda.pydata.org/docs/test-drive.html) first if you have never used `conda`. (NB don't get confused with anaconda)

Due to some oddity, you must install a version of `conda` first.
Then we'll install the packages.

##Install `miniconda`

We will use the version for Python2 (since all script are written with py2 in mind, and will break with py3).
We will install `conda` into `/software/<USERID>/miniconda`.
Do **NOT** create the directory first, otherwise the install script will complain.

```
mkdir /software/${LOGNAME}
wget https://repo.continuum.io/miniconda/Miniconda2-latest-Linux-x86_64.sh
bash Miniconda2-latest-Linux-x86_64.sh
```

- Answer `yes` to license agreement

- Enter `/software/<USERNAME>/miniconda` when asked for install location (replacing <USERNAME> with your own)

- Answer `yes` to "Do you wish the installer to prepend the Miniconda2 install location
to PATH in your `/users/$LOGNAME/.bashrc ? [yes|no]`"

- Log out & back in. Check it installed ok:

```
which conda
```
should point to `/software/$LOGNAME/miniconda/bin/conda`, and

```
conda -h
```

should give you all the help text.

For reference:

- Downloads here: [Miniconda](http://conda.pydata.org/miniconda.html)

- Install instructions here: [Quick Install](http://conda.pydata.org/docs/install/quick.html#linux-miniconda-install)

##Create environment

The great thing about `conda` is that it is easy to specify the exact packages and their version to reproduce an environment.
These are specified in [conda_scans.yml](https://github.com/raggleton/NMSSM-Scan/blob/master/conda_scans.yml).

All you need to do is:

```
conda create --name scans --file conda_pandas.txt
```

Quick help:

**List all environments**: `conda info -e`

**List all packages in the current environment**: `conda list`

**Activate an environment**: `source activate <envName>`

**Leave/deactivate an environment**: `source deactivate`

**Update packages**: `conda update <package>` or `conda update -all` for all packages

**Save environment packages to yaml**: `./conda_freeze.sh`

##Running the CSV -> HDF5 script

First, activate your new environment:

```
source activate scans
```

Notice your prompt now has `[scans]` preprended to it.


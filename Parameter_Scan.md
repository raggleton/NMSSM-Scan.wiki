#Step 1: Parameter Scan

You will need:
- [NMSSMTools](http://www.th.u-psud.fr/NMHDECAY/nmssmtools.html) (duh doi)
- [htcondenser](https://github.com/raggleton/htcondenser) (python library to make HTCondor jobs on soolin)

and optionally:
- [HiggsBounds](http://higgsbounds.hepforge.org/) (apply Higgs _exclusion_ limits, e.g. charged Higgs mass)
- [HiggsSignals](http://higgsbounds.hepforge.org/) (apply _observed_ Higgs limits, e.g. rate of H -> ZZ)
- [SusHi](http://sushi.hepforge.org/) (better calc of cross-section? not really used)

I did once also add in support for `NMSSMCalc` and `SuperIso` but these tools have been superseded by NT, so we ignore them for now.
But check this assumption!

(These instructions assume you're on soolin)

##NMSSMTools

- Extract with `tar -xvzf NMSSMTools_*.tgz`

- Check it compiles locally first - see the README included with it, but it should just be:

```
cd NMSSMTools_*
make init
make
```

Test it compiled successfully:

```
./run SAMPLES/input.dat
```

To run on HTCondor, we put it on HDFS to be used later.
To do this (assuming you're in the NT dir):

```
cd ..
hdfs dfs -mkdir -p /user/${LOGNAME}/NMSSM-Scan/zips/
hdfs dfs -copyFromLocal NMSSMTools_*.tgz /user/${LOGNAME}/NMSSM-Scan/zips/
```

##htcondenser

- Clone the repo into `$HOME/htcondenser`:

```
cd
git clone git@github.com:raggleton/htcondenser.git
```

- Python libraries can be a bit tricky sometimes. To ensure this one is always found (even when using a `conda` env), we need to add it to `$PYTHONPATH`, and also its included executables to `$PATH`. The script `htcondenser/setup.sh` does this. To ensure it is run every time you log in, add it to your `.bashrc`:

```
echo "source ~/htcondenser/setup.sh" >> ~/.bashrc
```

- Log out and back in to test whether this has worked.

```
python -c "import htcondenser"
```

should return nothing (indicating you successfully import the module), and

```
which DAGstatus.py
```

should return `~/htcondenser/htcondenser/exe/DAGstatus.py`

##HiggsBounds

- Extract with `tar xvzf HiggsBounds-*.tar.gz`

- Compile locally by doing

```
cd HiggsBounds-*
./configure
make
```
- Test it compiled correctly:

```
./HiggsBounds LandH part 3 1 'example_data/HB_randomtest50points_'
```

- Zip back up

- Transfer the zip to HDFS:

```
cd ..
hdfs dfs -copyFromLocal HiggsBounds-*.tar.gz /user/${LOGNAME}/NMSSM-Scan/zips/
```

##HiggsSignals

- Extract with `tar xvzf HiggsSignals-1.4.0.tar.gz`

- Compile locally by doing

```
cd HiggsSignals-*
./configure
make
```

- Test it compiled correctly:

```
./HiggsSignals latestresults peak 2 part 3 1 example_data/mhmax/mhmax_
```

- Transfer the zip to HDFS:

```
cd ..
hdfs dfs -copyFromLocal HiggsSignals-*.tar.gz /user/${LOGNAME}/NMSSM-Scan/zips/
```

##Running scan program locally

Do by running [NMSSMScan.py](../blob/master/NMSSMScan.py).
This requires:

- An input card template (e.g. [Proto_files/inp_PROTO.dat](../blob/master/Proto_files/inp_PROTO.dat))

- A JSON file with parameters to scan over and their ranges (e.g. [paramRange_smallMa1.json](../blob/master/paramRange_smallMa1.json))

- The location of the `NMSSMTools` directory

It can also accept arguments for number of points to run over, output directory for files, and directories for HiggsBounds/HiggsSignals.
Specifying the latter will run those programs.
See help with `./NMSSMScan.py -h`.

The JSON file works as follows: each entry is a `{key: dict}`. The key (e.g. `KAPPA`) defines which line is changed in the card template, by searching for a line with a comment matching that word.
The dict has two values: `min` and `max`. These determine the lower and upper limits of a uniform random number generator, from which a value is taken for the parameter, for each point in the scan.
Of course, setting these to be the same fixes that value (or you can remove it from the JSON file altogether.)
Finally, note that any keys starting with an underscore are assumed to be comments and will not be used.

##Running scan program on HTCondor

Do by running [submit_scan_condor_new.py](../blob/master/submit_scan_condor_new.py).
NB make sure you are **not** in a `conda` environment.
You will need to set several variables:

- Number of parallel jobs, and number of points to cover per job

- A short job description. This is used for the output dir, and the eventual binary. Good idea to include NT version, and JSON name or goal (e.g. "largeTanBeta")

- Input card template

- Parameter settings JSON file

There are also settings for output directory HDFS, and job log directory on `/storage`.
The defaults should be pretty sensible.

Note that running this will create a local directory, `jobs_{JOB_DESC}`. This makes future analysis steps easier.

The controlling script run on HTCondor is [HTCondor/runScan_condor.sh](../blob/master/HTCondor/runScan_condor.sh).
In it, you should change:

- Which additional programs to run (e.g. `doHiggsBounds`)

- Which program versions to use


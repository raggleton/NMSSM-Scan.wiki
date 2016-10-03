#NMSSM-Scan

This performs parameter scans using [NMSSMTools](http://www.th.u-psud.fr/NMHDECAY/nmssmtools.html).
Originally based on Daniele Barducci's code.

There are 4 parts to running this code:

1) [parameter point scan](Parameter_Scan.md)

2) [converting spectrum files (SLHA) into CSV](SLHA_to_CSV.md)

3) [converting CSV into HDF5 binary files](CSV_to_HDF5.md)

4) [use the HDF5 binaries to make lots of interesting plots](Using_HDF5.md)

Steps 1, 2, and 3 are done on HTCondor (but can also be done locally if desired).
Step 4 is done locally (although watch this space for doing it on Soolin Mk2...).

The SLHA files have lots of information, but are too unwieldy to analyse en mass.
They are also based around Fortran (bleurgh).
We convert them to CSV files, which are human readable but very portable.
The CSV files are converted to an HDF5 binary so that a) the memory footprint is lower when analysing a large number of points, b) it is faster and easier to load a single HDF5 file than iterate over a large number of CSVs.
Of course, this may change in future due to time/memory/experience.

Plotting is done using the `pandas` (which can read HDF5 files) + `matplotlib` packages, in jupyter workbooks.
Although this does not bring the benefit of a proper editor/IDE, it is *very* good for exploratory analysis, and allows mixing markdown, latex, and code to produce a modern "notebook".
It also allows easy and quick conversion to a PDF document (or other formats) to show off results.

Stages 3 and 4 are what worked for me (as a python enthusiast): you might want to try your own thing, since there's a learning curve with matplotlib, numpy, and pandas.

###This repository
- Clone this repo (you'll need to do locally (for plotting) **and** on the remote machine (for doing the scans and analysing the SLHAs)):
```
git clone git@github.com:raggleton/NMSSM-Scan.git # ssh
# or
git clone https://github.com/raggleton/NMSSM-Scan.git
```

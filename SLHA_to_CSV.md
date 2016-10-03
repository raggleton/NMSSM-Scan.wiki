#Step 2: Converting Spectrum Files (SLHA) Into CSV

We store information about all points from one set of jobs into CSV files. This converts SLHA format spectrum files that NMSSMTools outputs into a table of data, with columns representing quantities we're interested in (e.g. Higgs masses), and rows representing a point in parameter space.

Note that this will output several CSV files for each set of input files:

- `output*.csv` which contains **all** points with 0 < ma1 < 60 GeV

- `output_ma1Lt11*.csv` which contains **all** points with 0 < ma1 < 11 GeV

- `output_good*.csv` **CURRENTLY BROKEN** ~~which contains points points with 0 < ma1 < 60 GeV **and** passing all experimental constraints, except ones we specify in the subroutine `checkExpPermutations`()~~

##Running conversion program locally

[analyse_scans.py](../blob/master/analyse_scans.py) is the script used to run the conversion jobs.

Usage:

```
./analyse_scans.py <input dir of SLHA files> --oDir <outputDir for CSV files>
```

and for help/other options:

```
./analyse_scans.py -h
```

This script pulls values from certain fields, which are defined in several files: [NMSSMToolsFields.py](../blob/master/NMSSMToolsFields.py), and [HiggsBoundsSignalsFields.py](../blob/master/HiggsBoundsSignalsFields.py).

([NMSSMCalcFields.py](../blob/master/NMSSMCalcFields.py), [SuperIsoFields.py](../blob/master/SuperIsoFields.py) also exist but are not populated).

Each value you want to extract is stored in a `Field` object.
For example, to capture the value of tan(beta) from this line in the SLHA file:

```
BLOCK MINPAR
     3     2.80000000E+01   # TANBETA(MZ)
```

we use the `Field`:

```python
Field(block='MINPAR', name="tgbeta", type=float,
      regex=re.compile(r' +3 +([E\d\.\-\+]+) +\# TANBETA\(MZ\)'),
      comment=''),
```

Here we have specified several fields:

- `block` - which `BLOCK` the field is in

- `name` - the name of the field, to be used in the CSV file

- `type` - field type (float, str, etc) to convert from the extracted string

- `regex` - the regular expression string used to find the field and extract the value. Note the `r` infront of the string - this tells python it is a raw/literal string, i.e. do not interpret `\n` as a newline

- `comment` - an optional comment to make identifying the chosen like faster. If this is `''` or `None`, it will be set automatically using the regex.

The `regex` string may be difficult if you don't know regex.

A breakdown of the regex:

```
 +  # one or more spaces
3   # the number 3
 +  # one or more spaces
(   # () capture the value that you want, and store it in the variable \1
    [E\d\.\-\+]+  # Look for one or more of: the letter E, a number (\d), a period, a plus sign. The backslashes ensure these characters are captured literally, as they have alternate meanings in regex
)
 +  # one or more spaces
\# TANBETA\(MZ\)  # This is the comment in the SLHA file. We have escape the hashtag and brackets with backslashes.
```

Note the use of "one or more spaces" rather than "5 spaces" - this is because we cannot guarantee the formatting - just that there will be _at least one_ space separating the values.

##Running conversion program on HTCondor

To run this on HTCondor, use [submit_analysis_condor_new.py](../blob/master/submit_analysis_condor_new.py).
All you need to do is:

```
./submit_analysis_condor_new.py <job dir1> <job dir2> ...
```

where `<job dir>` is the name of a job directory as created by `submit_scan_condor_new.py` (hence why it creates those dirs). **NOTE** you should only use the base directory name (`jobs_X_Y`), **not** the full path.
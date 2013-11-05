The [utils](https://github.com/synthicity/urbansim/tree/master/synthicity/utils) directory contains a few easy-to-use Python utilities.

[misc.py](https://github.com/synthicity/urbansim/blob/master/synthicity/utils/misc.py) contains the following miscellaneous helper functions.

**run_model** is discussed in [this](wiki/modelsystem) section.

**data_dir()** returns the default data directory for this installation - by default at os.environ['DATA_HOME']+'/data'

**runs_dir()** returns the default runs directory (the directory to which simulation hdf5 files are written) for this installation - by default at os.environ['DATA_HOME']+'/runs'

**output_dir()** returns the default output directory (the directory to which model estimation debug output is written) for this installation - by default at os.environ['DATA_HOME']+'/output'

**writenumpy(series,name,outdir=".")** write numpy writes a Series out to a npz file suitable for reading in GeoCanvas.

**writenumpy_df(df,outdir=".")** writes each Series in a DataFrame out to multiple npz files suitable for reading in GeoCavas.

=========================

There are a number of helper function that are used within UrbanSim but will be of less use to an end user.  They will be described very briefly here:

**series64bitto32bit(s)** convert from 64 bit to 32 bit to save memory.  

**df64bitto32bit(tbl)** does the same thing for a whole table.

**naicsname(val)** converts NAICS sector ids to sector names

**resultstotable(fnames,results)** writes statsmodels results to a pretty printed table on the console. 

**resultstocsv(fit,fnames,results,filename,hedonic=0,tolatex=1,tblname=None)** writes the same output to a csv.  

**resultstolatex(fit,fnames,results,filename,hedonic=0,tblname=None)** writes the same output to an hedonic.

**get_run_number()** returns the automatically incremented unique run number for this execution of UrbanSim (this call also increments the run number)
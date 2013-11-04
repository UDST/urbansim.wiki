The [utils](https://github.com/synthicity/urbansim/tree/master/synthicity/utils) directory contains a few easy-to-use Python utilities.

[misc.py](https://github.com/synthicity/urbansim/blob/master/synthicity/utils/misc.py) contains the following miscellaneous helper functions.

**run_model** is discussed in [this](wiki/modelsystem) section.

**data_dir()** returns the default data directory for this installation - by default at os.environ['DATA_HOME']+'/data'

**runs_dir()** returns the default runs directory (the directory to which simulation hdf5 files are written) for this installation - by default at os.environ['DATA_HOME']+'/runs'

**output_dir()** returns the default output directory (the directory to which model estimation debug output is written) for this installation - by default at os.environ['DATA_HOME']+'/output'
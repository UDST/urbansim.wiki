Right now, every model system has a [run_json.py](https://github.com/synthicity/urbansim/blob/master/example/run_json.py) script which executes all the models for the estimation/simulation.  This is subject to change in the future, but it's a very simple and flexible way to execute a simulation.

The sample shown below simply creates the dataset, calls "run_model" in the _misc_ module to execute the model.  First, each model is passed "estimate=1" to perform estimation and then a for loop is executed for the number of simulated years and "run_model" is called again for simulation.  The actual JSON models that will get executed are passed on the command line - I typically call the model system with a [one line shell script](https://github.com/synthicity/urbansim/blob/master/example/run.sh).

Remember that pseudocode we [discussed before](wiki/primer) - not so pseudo now is it?

This code also writes hdf5 files with all the coefficients that were estimated as well as the all the attributes that were simulated.  Feel free to separate estimation from simulation if you so choose!

```
import os, json, sys, time
from synthicity.utils import misc
import dataset

args = sys.argv[1:]

dset = dataset.MRCOGDataset(os.path.join(misc.data_dir(),'mrcog.h5'))
num = misc.get_run_number()

if __name__ == '__main__':
  for arg in args: misc.run_model(arg,dset,estimate=1)
  numyears = 30
  for i in range(numyears):
    for arg in args: misc.run_model(arg,dset,show=False,estimate=0,year=2010+i)
  dset.save_coeffs(os.path.join(misc.runs_dir(),'run_drive_%d.h5'%num))
  dset.save_output(os.path.join(misc.runs_dir(),'run_drive_%d.h5'%num))
```
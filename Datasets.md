Every UrbanSim project you work with should have a dataset.py class, and an example is given below.

Simply put, the dataset class the layer which sits between all UrbanSim models and the data that they operate on - the models have access to this class via an objects called _dset_.  You can access _dset_ in table specifications, filters, variable definitions and pretty much anything else.

Note that a filename is passed to the Dataset class when it is being instantiated.  This filename is the path to an hdf5 file which contains the majority of the data used by UrbanSim and will be used to create a pytables HDFStore for internal use in dataset.py.  By default, calling dset.tablename looks up the table referred to be "tablename" in the hdf5 file.

All of your custom dataset classes should inherit from synthicity.urbansim.dataset, as the one below does.  This implements some basic functionality, including the storing and loading of coefficients for models, the storing and loading of tables, and perhaps most importantly, mapping the dset.tablename syntax to the method dset.fetch_tablename.

This last one is important.  To perform any specific implementation tasks for a given table, create a fetch_TABLENAME method like the fetch_factual and fetch_homesales methods below.  These methods will then be called whenever dset.factual or dset.homesales is called within a model.

There are two main reasons for doing this.  The first is because you want to read data from somewhere besides the default HDFStore.  For instance, the fetch_factual and fetch_homesales both read from csv files instead.  Pandas can easily read from any number of datasources including sql data sources, json files, etc.  But any data source available in Python can be made accessible here.

The second is because there are data "munging" tasks that needed to be performed whenever a table is read.  The fetch_annual_job_relocation_rates method below is an example of this sort of task.  In this case, the data is still read from annual_job_relocation_rates table in the HDFStore, but the Pandas index was set incorrectly so it is reset.  Sometimes there overrides can be "quick and dirty" and other times they can be quite substantial.  The scope of these methods is completely up to the workflow of the user.  It is my recommendation that no long-running tasks be put in the method, as this will impede performance, but my functions are often a dozen or more lines.

```python
import numpy as np, pandas as pd
import time, os
from synthicity.utils import misc
from synthicity.urbansim import dataset, networks

# this is the central location to do all the little data format issues that will be needed by all models

class BayAreaDataset(dataset.Dataset):

  def __init__(self,filename):
    super(BayAreaDataset,self).__init__(filename)

  def fetch_annual_job_relocation_rates(self):
    return self.store["annual_job_relocation_rates"].reset_index()

  def fetch_homesales(self):
    return pd.read_csv(os.path.join(misc.data_dir(),'homesales.csv'))

  def fetch_factual(self):
    return pd.read_csv(os.path.join(misc.data_dir(),'factual_places.csv'))

  def filter_pois(self,filt,field="category",sub=1):
    df = self.fetch('factual')
    if sub: df = df[df[field].str.contains(filt,na=False)]
    else: df = df[df[field].str.equals(filt,na=False)]
    return df
```
Every UrbanSim project you work with should have a dataset.py class, and an example is given below.

Simply put, the dataset class is the layer which sits between all UrbanSim models and the data that they operate on - the models have access to this class via an object called _dset_.  You can access _dset_ in table specifications, filters, variable definitions and pretty much anything else.

Note that a filename is passed to the Dataset class when it is being instantiated.  This filename is the path to an hdf5 file which contains the majority of the data used by UrbanSim and will be used to create a pytables HDFStore for internal use in dataset.py.  By default, calling dset.tablename looks up the table referred to by "tablename" in the hdf5 file.

All of your custom dataset classes should inherit from synthicity.urbansim.dataset, as the one below does.  This implements some basic functionality, including the storing and loading of coefficients for models, the storing and loading of tables, and perhaps most importantly, mapping the dset.tablename syntax to the method dset.fetch_tablename.

This last one is important.  To perform any specific implementation tasks for a given table, create a fetch_TABLENAME method like the fetch_factual and fetch_homesales methods below.  These methods will then be called whenever dset.factual or dset.homesales is called within a model.

There are two main reasons for doing this.  The first is because you want to read data from somewhere besides the default HDFStore.  For instance, the fetch_factual and fetch_homesales both read from csv files instead.  Pandas can easily read from any number of datasources including sql data sources, json files, etc.  But any data source available in Python can be made accessible here.

The second is because there are data "munging" tasks that needed to be performed whenever a table is read.  The fetch_annual_job_relocation_rates method below is an example of this sort of task.  In this case, the data is still read from annual_job_relocation_rates table in the HDFStore, but the Pandas index was set incorrectly so it is reset.  Sometimes these overrides can be "quick and dirty" and other times they can be quite substantial.  The scope of these methods is completely up to the workflow of the user.  It is my recommendation that no long-running tasks be put in the method, as this will impede performance, but my functions range from one line up to a dozen or more lines.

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

There are a few methods in the default dataset.py class that are worth mentioning briefly here.

_**Table Manipulation:**_

**save_toinputfile(name, df)** saves a dataframe back to the original hdf5 file.  By default, the original hdf5 file is **never** modified.

**save_tmptbl(name, df)** does exactly the opposite, saving the file temporarily in a way that will never be written to disk for permanent storage.

**save_table(name)** specifies the name of a table that should be written to disk the next time save_output is called.

**save_output(filename)** writes all tables that should be stored permanently to disk at the location specified by filename.

_**Coefficient manipulation:**_

**save_coeffs(filename)** saves any coefficients of models to disk at the specified filename.

**store_coeff(name,value,fnames)** stores the vector of coefficients represented by value under the name "name" with an optional associated vector of variable names specified by fnames.

**load_coeff(name)** returns the coefficients stored under "name"

**load_fnames(name)** returns the fnames stored under "name"

**load_coeff_series(name)** returns a Pandas series of coefficients keyed by fname and with values that represent the coefficients

_**Storage and use of simulated attributes:**_

**store_attr(name,year,value)** is the best way to save a simulated attribute.  _value_ should be a Pandas series that is saved with the given name and year.  When the output is written to disk, a dataframe will be stored under the name with columns for every year that was stored.

**load_attr(name,year)** is the best way to load a simulated attribute.  This is the mechanism a model uses to act on the results of a previous model.  In fact, it is the primary way for models to communicate with each other at all.  One model simulates an attribute which gets stored using store_attr and some later model can access that data using load_attr.

_**Other methods:**_

**compute_range(attr,dist,agg)** is used to perform simple accessibility aggregations using data from the travel model.  This function is quite short so I encourage reading it all, but it's power is not to be underestimated.  Passing in an attribute which is keyed on zone_id and having a standard UrbanSim "travel_data" table allows the aggregation of all values within a zone-to-zone distance specified by "dist."  The default aggregation is "sum."  This method can be used to sum all of the attribute within a travel time provided by the travel model.

**join_for_field(table,tblname,foreign_key,fieldname)** is a shortcut for ```pd.merge(table,self.fetch(tblname)[ [ fieldname ] ],left_on=foreign_key,right_index=True)```.  Basically you want to access a field in another table using the foreign key in the left table which is the index in the right table (this occurs a **lot** in UrbanSim).  I eventually realized this is the same as dset.tblname.fieldname[table.foreign_key] which is more or less intuitive depending on how you look at it.
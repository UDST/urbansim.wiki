The data access layer for UrbanSim is called the Dataset and a full implementation is located [here]
(https://gist.github.com/fscottfoti/fc1b592d58b2c2faebe8).

The dataset class should inherit from the UrbanSim [dataset](https://github.com/synthicity/urbansim/blob/master/urbansim/utils/dataset.py) class, the primary purpose of which is to write the Pandas [HDFStore](http://pandas.pydata.org/pandas-docs/dev/api.html#hdfstore-pytables-hdf5) but to only read from disk once and to store and edit a copy of the result in memory.

Note that setting a variable dset to an instance of the Dataset class and then calling dset.buildings would return the dataframe called "buildings" which is stored in the HDFStore file.  In many cases, it is more useful to store scenario assumptions in files which are easier to edit using ubiquitous tools like Microsoft Excel.  In these cases, the relevant CSV files can be stored in the data directories and the access methods can be implemented using fetch_TABLENAME methods like the one [here](https://gist.github.com/fscottfoti/fc1b592d58b2c2faebe8#file-dataset-py-example-L39).  This method reads the file from disk using the Pandas read_csv method, although by implementing the data access in a general framework in this way, the model system does not need to know where and how the data is permanently stored.

*All data should be read via the Dataset class in this way, but it not required that all data be read from the HDFStore.  Anything that creates a Pandas DataFrame is equally valid.  For instance, a dataset could be written which reads and writes directly from a database, although this kind of implementation would be slower.*

The Dataset class also provides the concept of views.  This is one of the most complicated aspects of the modeling system and warrants some detailed explanation.

### Dataset Views




The data access layer for UrbanSim is called the Dataset and a full implementation is located [here]
(https://gist.github.com/fscottfoti/fc1b592d58b2c2faebe8).

The dataset class should inherit from the UrbanSim [dataset](https://github.com/synthicity/urbansim/blob/master/urbansim/utils/dataset.py) class, the primary purpose of which is to write the Pandas [HDFStore](http://pandas.pydata.org/pandas-docs/dev/api.html#hdfstore-pytables-hdf5) but to only read from disk once and to store and edit a copy of the result in memory.

Note that setting a variable dset to an instance of the Dataset class and then calling dset.buildings would return the dataframe called "buildings" which is stored in the HDFStore file.  In many cases, it is more useful to store scenario assumptions in files which are easier to edit using ubiquitous tools like Microsoft Excel.  In these cases, the relevant CSV files can be stored in the data directories and the access methods can be implemented using fetch_TABLENAME methods like the one [here](https://gist.github.com/fscottfoti/fc1b592d58b2c2faebe8#file-dataset-py-L39).  This method reads the file from disk using the Pandas read_csv method, although by implementing the data access in a general framework in this way, the model system does not need to know where and how the data is permanently stored.

*All data should be read via the Dataset class in this way, but it not required that all data be read from the HDFStore.  Anything that creates a Pandas DataFrame is equally valid.  For instance, a dataset could be written which reads and writes directly from a database, although this kind of implementation would be slower.*

The Dataset class also provides the concept of views.  This is one of the most complicated aspects of the modeling system and warrants some detailed explanation.

### Dataset Views

DataSet views inherit from the [CustomDataFrame class](https://github.com/synthicity/urbansim/search?q=CustomDataFrame) which wraps one of the dataframes from the underlying dataset class.  For instance, the [example](https://gist.github.com/fscottfoti/fc1b592d58b2c2faebe8) from above has objects that wrap the Households, Jobs, Buildings, and Parcel classes (and a few other small classes for model estimation).  The purpose of the custom dataframe is four-fold.

1. Primarily, this is a place to define variables on the *natural* dataframe for a variable computation, where natural is defined as the one which supplies the correct index.  *For instance, a groupby on the zone_id is a variable on the Zones dataframe since that dataframe uses zone_id as the index and the groupby returns a series which is also indexed on zone_id.*

2. Secondarily, these views provide a way to transfer data from one dataframe to another.  The [reindex](https://gist.github.com/fscottfoti/fc1b592d58b2c2faebe8#file-dataset-py-L203) command is used frequently to take an attribute from another dataframe and apply it to this one using a foreign key.  *For instance, a parce_id on the buildings dataframe can be used to reindex an attribute from the parcel dataframe to the buildings dataframe."

3. Next, variables can be defined as [strings](https://gist.github.com/fscottfoti/fc1b592d58b2c2faebe8#file-dataset-py-L282) using the "@variable" decorator.  When the function returns a string, the python evaled with local variables that have the names defined in the [views](https://gist.github.com/fscottfoti/fc1b592d58b2c2faebe8#file-dataset-py-L85) method.

4. Finally, the CustomDataFrame resolves all dependencies between variable computations and  


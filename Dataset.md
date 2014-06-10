The data access layer for UrbanSim is called the Dataset and a full implementation is located [here]
(https://gist.github.com/fscottfoti/fc1b592d58b2c2faebe8).

The dataset class should inherit from the UrbanSim [dataset](https://github.com/synthicity/urbansim/blob/master/urbansim/utils/dataset.py) class, the primary purpose of which is to write the Pandas [HDFStore](http://pandas.pydata.org/pandas-docs/dev/api.html#hdfstore-pytables-hdf5) but to only read from disk once and to store and edit a copy of the result in memory.

Note that setting a variable dset to an instance of the Dataset class and then calling dset.buildings would return the dataframe called "buildings" which is stored in the HDFStore file.  In many cases, it is more useful to store scenario assumptions in files which are easier to edit using ubiquitous tools like Microsoft Excel.  In these cases, the relevant CSV files can be stored in the data directories and the access methods can be implemented using fetch_TABLENAME methods like the one [here](https://gist.github.com/fscottfoti/fc1b592d58b2c2faebe8#file-dataset-py-L39).  This method reads the file from disk using the Pandas read_csv method, although by implementing the data access in a general framework in this way, the model system does not need to know where and how the data is permanently stored.

*All data should be read via the Dataset class in this way, but it not required that all data be read from the HDFStore.  Anything that creates a Pandas DataFrame is equally valid.  For instance, a dataset could be written which reads and writes directly from a database, although this kind of implementation would be slower.*

The Dataset class also provides the concept of views.  This is one of the most complicated aspects of the modeling system and warrants some detailed explanation.

## Dataset Views

Dataset views inherit from the [CustomDataFrame class](https://github.com/synthicity/urbansim/search?q=CustomDataFrame) which wraps one of the dataframes from the underlying dataset class.  For instance, the [example](https://gist.github.com/fscottfoti/fc1b592d58b2c2faebe8) from above has objects that wrap the Households, Jobs, Buildings, and Parcel classes (and a few other small classes for model estimation).  The purpose of the custom dataframe is four-fold.

1. Primarily, this is a place to define variables on the *natural* dataframe for a variable computation, where natural is defined as the one which supplies the correct index.  *For instance, a groupby on the zone_id is a variable on the Zones dataframe since that dataframe uses zone_id as the index and the groupby returns a series which is also indexed on zone_id.*

2. Secondarily, these views provide a way to transfer data from one dataframe to another.  The [reindex](https://gist.github.com/fscottfoti/fc1b592d58b2c2faebe8#file-dataset-py-L203) command is used frequently to take an attribute from another dataframe and apply it to this one using a foreign key.  *For instance, a parcle_id on the buildings dataframe can be used to reindex an attribute from the parcel dataframe to the buildings dataframe."

3. Next, variables can be defined as [strings](https://gist.github.com/fscottfoti/fc1b592d58b2c2faebe8#file-dataset-py-L282) using the "@variable" decorator.  When the function returns a string, the python is eval-ed with local variables that have the names defined in the [views](https://gist.github.com/fscottfoti/fc1b592d58b2c2faebe8#file-dataset-py-L85) method.

4. Finally, the CustomDataFrame resolves all dependencies in variable computations and caches the results to increase performance.  For instance, a population density variable might be defined on the Zones objects using the code:

    @variable
    def popden(self):
        return "households.persons.groupby(households.zone_id).sum() / parcels.acres.groupby(parcels.zone_id).sum()"

This popden variable can then be transferred to the Buildings object using a variable:

    @variable
    def popden(self):
        return "reindex(zones.popden, buildings.zone_id)"

This also uses the buildings.zone_id attribute which is actually stored with the parcels.

    @variable
    def zone_id(self):
        return "reindex(parcels.zone_id, buildings.parcel_id)"

Of course the modeler needs to know none of this, simply create variables on the "natural" dataframe and the dependencies will be resolved automatically.  When using the [buildings view](https://gist.github.com/fscottfoti/98ce13f9abc93e59b255#file-models-py-L9) in the models.py, the popden variable is available for use in any model specification and UrbanSim will compute the complete list of dependencies for that variable.  Additionally, by default results will be cached so that, for instance, the zone_id only needs to be transferred from the parcels to the buildings object exactly once as this is an expensive operation.  Note that [clearing the cache](https://gist.github.com/fscottfoti/98ce13f9abc93e59b255#file-models-py-L40) is one of the model entry points and should be called every year of the simulation so that variables can be recomputed each year.

5. Any Python variable is computable by this infrastructure, and Python variables can be defined with the "@property" decorator. An [example](https://gist.github.com/fscottfoti/fc1b592d58b2c2faebe8#file-dataset-py-L259) computes scenario specific zoning using CSV files in the data directory.

### Issues to be resolved

There are a short list of issues in the Dataset class that will be resolved soon but which are worth noting here.

1. First and foremost, reindexes should be implicit.  Accessing the zone_id on the buildings dataset should search the object hierarchy for the zone_id attribute (which is usually part of the parcels dataframe) and reindex appropriately.

2. Second, reindexing from the same dataframe multiple times is expensive and a merge should be substituted where appropriate.

3. The "@property" methods are not currently cached.  This should be done using an "@cached_property" decorator.

4. Finally, the build_df method creates a dataframe from the view taking a list of (possibly computed) fields to add to the dataframe.  This list is typically omitted which computes all available attributes.  This is expensive, and where possible a list of attributes should be taken from model expressions to make build_df methods more efficient.

*Setting dset.debug=True will print debug information to show the entire variable dependency tree to show where primary attributes, computed attributes, and cached attributes are used.*
The scripts are all stored in the [scripts directory](https://github.com/synthicity/urbansim/tree/master/scripts).  They are all very short utility scripts written in Python that can be run from the command line to do some basic activities.

**init.py** is a sample script that can be run to do some basic imports (it's primarily used for demos).

**cache_to_hdf5.py** is an example script for converting the old-style UrbanSim caches into an hdf5 representation.  It will need to be modified for your specific data.

**fetch_data.py** is an example script for downloading data from a Postgres database into an hdf5 file.  This is usually the beginning of the UrbanSim workflow as it allows storing data permanently in the the database but dumping to a local store for fast interaction via Pandas.

**view_hdf5.py** is a script that prints and describes all tables in a given hdf5 file.  Pass the hdf5 file as an argument which lets you look at UrbanSim input and output files.

**condense_hdf5.py** is a script that removes all variables from an hdf5 that are not referred to in the json configuration files anywhere.  Use this to "freeze" your models for easy distribution of data - in many cases this can reduce file sizes by 10x or more (the variables won't be available in the new hdf5 file if you want to change your models in the future).
Click here to see an example of a nearly complete [model file](https://gist.github.com/fscottfoti/98ce13f9abc93e59b255).  This example is the active model file for the current early implementation for the Bay Area.

The main point of the models.py file is to define the "entry points" into the model system.  Although UrbanSim provides the general infrastructure for a [RegressionModel](http://synthicity.github.io/urbansim/models/regression.html), it is the models.py file which adds the semantic information that a modeler expects.  In the Bay Area, there are three price/rent hedonics which all use the RegressionModel and these are defined with the entry points rsh_estimate, rrh_estimate, and nrh_estimate for estimation and rsh_simulate, rrh_simulate, and nrh_simulate for simulation on the entire population of buildings.

Notice that these are frequently extremely small stubs like the one below that pass a Pandas DataFrame into the estimation and configure the model using a [configuration file](wiki/Configuration-Files) in the yaml format.  The rsh_estimate knows to read the configuration file, estimate the model defined in the configuration on the dataframe passed in, and write the estimated coefficients back to the same configuration file.

    def rsh_estimate(dset):
       return ymr.hedonic_estimate(homesales_df(dset), "rsh.yaml")

For simulation, the stub is only slightly more complicated - in this case the model is simulating an output based on the model we estimated above, and the resulting Pandas Series needs to be stored on a dataframe with a given attribute name (in this case to dset.buildings and to the residential_sales_price attribute).

    def rsh_simulate(dset):
        return ymr.hedonic_simulate(buildings_df(dset), "rsh.yaml",
                                dset.buildings, "residential_sales_price")

The model also contains an example for [estimation](https://gist.github.com/fscottfoti/98ce13f9abc93e59b255#file-models-py-L122) of an LCM and [simulation](https://gist.github.com/fscottfoti/98ce13f9abc93e59b255#file-models-py-L131) of the same.

Note that every model needs in entry point in the models.py, including transition models and relocation models if they are used in the modeling application.

Of course models.py is extremely flexible - any method which reads and writes to the dataset class can be considered a model in this framework.  Models with more logic than the stubs above are common, for instance the [method](https://gist.github.com/fscottfoti/98ce13f9abc93e59b255#file-models-py-L177) for estimating real estate feasibility.  

A typical workflow would be to add a method to a regional models file and if this method is of general use to multiple regions, the method can be documented and tested and added to the general UrbanSim infrastructure for the next release.  In this way UrbanSim supports both completely custom models as well as the completely standard set of UrbanSim models.  Truly, this approach is flexible enough that any sort of data processing pipeline can be reframed with this approach and future work will include data cleaning pipelines, etc.




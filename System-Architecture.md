The architecture for UrbanSim divides the modeling system into three components:

1. The [configuration files](Configuration-Files) which specify a model and store the state (e.g. the estimated coefficients).

2. The [entry points](Models) for models.

3. The [data access layer](Datasets).

Additionally, sample IPython Notebooks are available to describe typical workflows an UrbanSim user might follow, for instance this [one](http://nbviewer.ipython.org/urls/gist.githubusercontent.com/fscottfoti/a440b177fff7181886d5/raw/b5e7a15f94021289d48cca0e4964caa4c93ec556/estimation%20notebook) which shows the easiest way to run an estimation (this notebook is described [here](model-estimation)).

These components are described in more detail in the link above, but an example of how they tie together can be described here.  As the canonical case, take the example of a residential sales hedonic model used to perform an ordinary least squares regression on a table of building data.  The best practice would be to store the building data in an Pandas HDFStore, and can include millions of rows (all of the buildings in a region) and attributes like square footage, lot size, number of bedrooms and bathrooms and the like.  Importantly, the dependent variable should also be included which in this case might be the assessed or observed price of each unit.

Now, a typical setup would pass the buildings dataframe to a Buildings "view" which is defined in dataset.py like the one [here](https://gist.github.com/fscottfoti/fc1b592d58b2c2faebe8#file-dataset-py-L98). The view is then accessed in a models.py file like the one [here](https://gist.github.com/fscottfoti/98ce13f9abc93e59b255#file-models-py-L9).  Finally, a model entry point is defined which combines the view with a model configuration file which is done [here](https://gist.github.com/fscottfoti/98ce13f9abc93e59b255#file-models-py-L59).  The model [configuration file](https://gist.github.com/fscottfoti/8bfeb7b83f4d7bfdfa8d) specifies the small number of parameters necessary to build the model.

A process like the one described above is then repeated for each model.  Note that there is often some overlap in data needs for different models - for instance all three hedonic price models in this implementation using the same buildings view to compute the relevant variables (although the variables that are utilized are often different).  This is why they can be thought of as separate modules in which dataset.py provides views to all the basic objects used by UrbanSim and models.py creates model entry points which combine the relevant views with configuration files (and occasionally custom code) to represent the behavior of interest to the urban modeler.
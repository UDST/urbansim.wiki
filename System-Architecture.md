The architecture for UrbanSim divides the modeling system into three components:

1. The [configuration files](Configuration-Files] which specify a model and store the state (e.g. the estimated coefficients).

2. The [entry points](Models) for models.

3. The [data access layer](Datasets).

Additionally, sample IPython Notebooks are available to describe typical workflows an UrbanSim user might follow, for instance this [one](http://nbviewer.ipython.org/urls/gist.githubusercontent.com/fscottfoti/a440b177fff7181886d5/raw/b5e7a15f94021289d48cca0e4964caa4c93ec556/estimation%20notebook) which shows the easiest way to run an estimation (this notebook is described [here](model-estimation)).
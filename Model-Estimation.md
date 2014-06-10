Click [here](http://nbviewer.ipython.org/urls/gist.githubusercontent.com/fscottfoti/a440b177fff7181886d5/raw/b5e7a15f94021289d48cca0e4964caa4c93ec556/estimation%20notebook) to see an example notebook for estimating the models of UrbanSim that can be statistically estimated (typically these are hedonic price models and MNL location choice models).

In this notebook you first auto-import the [models](wiki/models) and [dataset](wiki/dataset) modules.  You must specify location of the HDF5 file.

The next two lines preprocess the accessibility networks and compute the accessibility variables.

Finally, rsh_estimate(dset) performs the residential sales hedonic estimation, rrh_estimate(dset) does the same for the residential rent hedonic, and nrh_estimate(dset) does the same for the non-residential hedonic.

The estimation summaries are presented after each command and each of these commands performs a regression that is provided by Python statsmodels - documentation is [here](http://statsmodels.sourceforge.net/stable/generated/statsmodels.regression.linear_model.RegressionResults.html).

In cell 6, the three hedonic are then simulated, and these commands create prices and rents for every building in the Bay Area.  This must be done as the price variables are used as right-hand side variables in the location choice models.

Finally, the next three cells estimate the Household Location Choice Owner (hlcmo_estimate), Household Location Choice Renter (hlcmr_estimate) and Employment Location Choice (elcm_estimate) models.

No matter how complicated your regression or location choice models, the model entry points should never change.  The only time your models will change is if you want separate entry points - for instance if you want separate renter and owner models for the households LCMs.

Note that all models use configuration files in their implementation as is discussed in the [models](wiki/models) module.  These configuration files store the state necessary to change model specifications, to change the filters of buildings that this model applies to, etc.  Most importantly, these configuration files store the coefficients and statistical fit measures.  Because of this, and because these configuration files are managed on GitHub, there now exists an historical record of when coefficients changed and by whom, and the entire history of previous coefficients is available in case they are needed to recreate past results.
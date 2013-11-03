The general idea with the new UrbanSim is to make models more generic.  To oversimplify, a model is a Python script that reads and writes data, as simple as that.  What happens in that model is up to the model in question.

As such, this is a *very* flexible framework.  In it's most flexible conceptualization, it can be thought of as a wrapper for the Python statsmodels module, which enables the configuration of statistical models using ".json" configuration documents.  An example is worth many more words, so please view the canonical example below.

Each model is expected to depend on Pandas functionality and on data that is mostly stored in hdf5 format (although other formats are easily supported, as long as they are supported by Pandas).  This example executes a hedonic model that is just a statsmodels linear regression.  In fact, **any regression at all** could be configured in json this way, not just one that predicts home values.

To summarize (detailed information on all the parameters is provided elsewhere in this documentation), the hdf5 table which contains the home values is specified, as well as the model to use, filers are used to remove invalid observations, _table_sim_ specifies a different table for simulation thant he one used for estimation, the dependent variable and independent variables are specified, and certain output names and filenames are specified.

Another great byproduct of this formulation is that all the code which executes a model exists in essentially [one file](https://github.com/synthicity/urbansim/blob/master/synthicity/urbansim/hedonicmodel.py).  A reasonably advanced user of Pandas ought to be able to peruse the file to find out exactly what the model does and to make any modifications necessary that are particular to their use case. 

Truly this is a flexible framework, and is perhaps too flexible for some users.  Many UrbanSim users will continue to use the OPUS framework as it is tailored to their use cases.  It is my hope that this sort of framework will be generally useful to anyone who uses statsmodels and does estimation and simulation of statistical models, which can perhaps be embraced by a much larger set of users than only those that simulate real estate markets.

```json
{
  "table": "dset.fetch('homesales')",
  "model": "hedonicmodel",
  "estimate_filters": [
    "_tbl_.unit_sqft < 10000",
    "_tbl_.Sale_price_flt > 30"
  ],
  "table_sim": "dset.building_filter(residential=1)",
  "merge": {
    "table":"dset.nodes.reset_index(level=0,drop=True)",
    "left_on":"_node_id0",
    "right_index":true
  },
  "dep_var": "Sale_price_flt",
  "dep_var_transform": "np.log",
  "var_lib_file": "var_lib.json",
  "ind_vars": [
    "historic","new","ln_unit_sqft","ln_lot_size"
  ],
  "output_names": [
    "coeff-reshedonic-sales.csv",
    "RESIDENTIAL HEDONIC MODEL (SALES)",
    "residential_sales_price",
    "residential_sales_price"
  ],
  "output_transform": "np.exp",
  "add_constant": true
}
```
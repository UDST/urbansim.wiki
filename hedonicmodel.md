An [hedonic model](https://github.com/synthicity/urbansim/blob/master/synthicity/urbansim/hedonicmodel.py) is a model which runs a regression on a set of variables to predict real estate prices or rents.  This model uses the statsmodels ordinary least squares to perform the regression.

Please read the section on the [minimodel](wiki/minimodel) first for an introduction on UrbanSim models.  Here is a description of the parameters that are available to hedonic models.

* **table** is the estimation table that will be used by statsmodels to run the regression.
* **table_sim** is also available if the simulation table is different from the estimation table.
* **merge** is an _optional_ table that will be merged with the estimation dataset to provide more variables that are available for estimation.  See the Pandas documentation for more information on [merge](http://pandas.pydata.org/pandas-docs/dev/merging.html).  Best practices are to use "table" for the estimation data for individual properties and "merge" to contain information on the neighborhood around the properties.
* **model** is always set to "hedonicmodel" for an hedonic model.
* **filters** are a list of filters that will be applied to "table" during both estimation and simulation.  Since this is a residential sales hedonic, I keep only building_type_ids less than 3 in the estimation dataset.  This is the same as running ```_tbl_ = _tbl_["_tbl_.building_type_id<3"]```.
* **estimate_filters** are additional filters that only run during estimation.  "simulate_filters" is also available to do filtering only during simulation.
* **segment** will perform a Pandas [groupby](http://pandas.pydata.org/pandas-docs/dev/groupby.html) operation on ```_tbl_``` before estimation.  This allows segmentation of the model which means different coefficients will be estimated for each group in the groupby output.  Keep in mind that groupby can run on multiple fields so segmentation is _very_ flexible.
* **dep_var** is the dependent variable of the regression.  It must exist in ```_tbl_```.
* **dep_var_transform** is an optional transformation to apply to the dependent variable - in this case I'm regressing on the log of the residential rent variable.
* **output_transform** is a transformation to apply after simulation.  It should be the inverse function of "dep_var_transform", which in this case is the exponential.
* **var_lib_file** specified the _variable library_ to use for variable specifications.  The 

Example hedonic:

```json
{
  "table": "dset.buildings",
  "merge": {
    "table":"dset.fetch('zones')",
    "left_on":"zone_id",
    "right_index":true
  },
  "model": "hedonicmodel",
  "filters":         ["_tbl_.building_type_id<3"],
  "estimate_filters": ["_tbl_.residential_units>0",
                      "_tbl_.improvement_value>40000"],
  "segment": ["building_type_id"],
  "dep_var": "unit_price_residential",
  "dep_var_transform": "np.log",
  "var_lib_file": "var_lib.json",
  "ind_vars": [
    "historic",
    "new",
    "year_built",
    "ln_parcel_acres",
    "ln_sqft_per_unit",
    "ln_average_income",
    "ln_population_in_range",
    "ln_time_to_downtown"
  ],
  "submodel_vars": {"2": [
    "historic",
    "new",
    "ln_average_income"
  ]},
  "add_constant": true,
  "output_names": [
    "mrcog-coeff-reshedonic-sales.csv",
    "MRCOG RESIDENTIAL HEDONIC MODEL (SALES)",
    "residential_sales_price_%s",
    "residential_sales_price"
  ],
  "output_transform": "np.exp"
}
```

Example variable library:

```
{
"income X average_income": "(_tbl_.income*_tbl_.average_income).apply(np.log1p)",
"ln_average_income": "_tbl_.average_income.apply(np.log1p)",
"ln_population_in_range": "_tbl_.population_in_range.apply(np.log1p)",
"ln_time_to_downtown": "_tbl_.time_to_downtown.apply(np.log1p)",
"ln_sqft_per_unit": "_tbl_.sqft_per_unit.apply(np.log1p)",
"income_quantile": "pd.qcut(_tbl_.income,4).labels",
"historic": "_tbl_.year_built < 1950",
"new": "_tbl_.year_built > 1990",
"ln_parcel_acres": "_tbl_.parcel_acres.apply(np.log1p)"
}
```
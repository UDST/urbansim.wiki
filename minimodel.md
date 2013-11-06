UrbanSim is designed to run numerous "models" in sequence, each of which is configured using the JSON file format (actually, you could write a model in pure Python if you wanted to).  The simplest included model is called the [minimodel](https://github.com/synthicity/urbansim/blob/master/synthicity/urbansim/minimodel.py) that only computes variables and thus has no statistical estimation.

I highly suggest digging into the actual code for these models to get a feel for what each model does.  The largest model is only about 150 lines of code and should be fairly comprehensible to people with experience with Python / Pandas.  The minimodel is about 15 lines of code.

The mini model introduces a few concepts which are true of all UrbanSim models.

Each model is passed global variables which are available to the code in your JSON file.  These include:

* **dset** gives you access to the dataset class you created and this is where all your data comes from.
* **year** is the year for the simulation, if simulating.  This allows you to compute lag variables (on previous years)
* **variables** is optional and gives access to variables.py file you can optionally create.  variables.py is a simple Python file that gives you a place to compute any variables that don't fit within the JSON paradigm. In the old UrbanSim these were simply called "Python variables" - now there's a file that contains all the code in one place, for all the implementation specific custom code.

Keep in mind that the dataset and variables class get passed in your [run_json](wiki/modelsystem) starter script.  You have complete control over where the data comes from and how to compute variables.

These are the parameters that are available to your minimodel:

* **table** is the name of the table to operate on.  This should be a Pandas DataFrame.  Specifying "dset.buildings" by default will look for your buildings table is your dataset class.  **This table will be accessible by the name ```_tbl_``` for any variables you want to create**.
* **writetotmp** stores the table temporarily under the specified name.  In this case, setting "writetotmp" will overwrite buildings so that any subsequent call to dset.buildings will include the variables computed by your minimodel.
* **model** tells the model system which model to execute.  This one is a "minimodel."
* **var_lib** contains the variable definitions.  It is a dictionary of key-value pairs where the keys are the variable names that get created and the values are the variable specifications.  The "zone_id" variable below takes the zone_id from dset.parcels and assigns it to dset.buildings.  In UrbanSim parlance, this variable performs a "disaggregate" of zone_id from to parcel to building.  The "zone_id" is now available to all subsequent models in the dset.buildings table.
* **ind_vars** is a list of the actual variables that will be computed.  "var_lib" is allowed to contain as many variable definitions as you want, but "ind_vars" tells the model system which variables to actually computed (this is for performance reasons, and later will be used to create actual model specifications).

```json
{
  "table": "dset.buildings",
  "writetotmp": "buildings",
  "model": "minimodel",
  "var_lib": {
    "zone_id": "dset.parcels.ix[_tbl_.parcel_id].zone_id.values",
    "parcel_acres": "dset.parcels.ix[_tbl_.parcel_id].parcel_acres.values"
  },
  "ind_vars": ["zone_id","parcel_acres"]
}
```
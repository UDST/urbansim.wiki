UrbanSim is designed to run numerous "models" in sequence, each of which is configured using the JSON file format (actually, you could write a model in pure Python if you wanted to).  The simplest included model is called the [minimodel](https://github.com/synthicity/urbansim/blob/master/synthicity/urbansim/minimodel.py) that only computes variables and thus has no statistical estimation.

I highly suggest digging into the actual code for these models to get a feel for what each model does.  The largest model is only about 150 lines of code and should be fairly comprehensible to people with experience with Python / Pandas.

The mini model introduces a few concepts:

Each model is passed global variables which are available to the code in your JSON file.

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
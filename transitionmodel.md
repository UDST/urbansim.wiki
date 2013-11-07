[Transition models](https://github.com/synthicity/urbansim/blob/master/synthicity/urbansim/transitionmodel.py) are used to increase (or hypothetically, decrease) the households, jobs, and development in a region according to targets set either via visioning processes or through macroeconomic modeling.

The household transition model shown below is a very simple transition model.  The parameters are as follows:

* **table** is the DataFrame to transition
* **writetotmp** is typically used to overwrite the same location as _table_
* **model** is always set to transitionmodel for a transition model
* **first_year** is to indicate that no transition will occur for this year
* **control_totals** is the name of a DataFrame which indicates the growth targets, and a sample file is shown below this JSON file
* **amount_field** is a field in the _control_totals_ DataFrame which sets the targets
* **geography_field** is used to specify the field that should be set to _-1_ for new agents

To briefly describe, the transition model in year 2011 would add 2000 new households (the difference between the _amount_field_ from 2010 to 2011) by sampling randomly from existing households and setting the _geography_field_ to _-1_ so that those households will get placed by the location choice model which is executed subsequent to this model.

```json
{
  "table": "dset.households",
  "writetotmp": "households",
  "model": "transitionmodel",
  "first_year": 2010,
  "control_totals": "dset.annual_household_control_totals",
  "geography_field": "building_id",
  "amount_field": "total_number_of_households"
}
```
```
      total_number_of_households
year                            
2010                      351317
2011                      353317
2012                      355317
2013                      357317
2014                      359317
2015                      361317
2016                      363317
2017                      365317
2018                      367317
...
```


Jobs transition model:

```json
{
  "table": "dset.jobs",
  "writetotmp": "jobs",
  "model": "transitionmodel",
  "first_year": 2010,
  "control_totals": "dset.annual_employment_control_totals",
  "geography_field": "building_id",
  "amount_field": "number_of_jobs"
}
```

Development transition model;

```json
{
  "table": "dset.buildings",
  "writetotmp": "buildings",
  "model": "transitionmodel",
  "first_year": 2010,
  "vacancy_targets": {
    "targets": "dset.target_vacancies",
    "supply": "dset.buildings.groupby('building_type_id').all_units.sum()",
    "demands": ["dset.households.groupby(dset.buildings.building_type_id[dset.households.building_id].values).size()",
                "dset.nhb_jobs().groupby(dset.buildings.building_type_id[dset.nhb_jobs().building_id].values).size()"]
  },
  "size_field": "all_units",
  "geography_field": "parcel_id"
}
```
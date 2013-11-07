[Transition models](https://github.com/synthicity/urbansim/blob/master/synthicity/urbansim/transitionmodel.py) are used to increase (or hypothetically, decrease) the households, jobs, and development in a region according to targets set either via visioning processes or through macroeconomic modeling.

The household transition model shown below is a very simple transition model.  The parameters are as follows:

* **table** is the DataFrame to transition
* **writetotmp** is typically used to overwrite the same location as _table_
* **model** is always set to transitionmodel for a transition model
* **first_year** is to indicate that no transition will occur for this year
* **control_totals** is the name of a DataFrame which indicates the growth targets, and a sample file is shown below this JSON file
* **amount_field** is a field in the control_totals DataFrame which sets the targets
* **geography_field** is used to specify the field that should be set to _-1_ for new agents

As an example, this transition model in year 2011 would add 2000 new households (the difference between the amount_field from 2010 to 2011) by sampling randomly from existing households and setting the geography_field to _-1_ so that new households will get placed by the location choice model which is executed subsequent to this model.

Household transition model:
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

The jobs transition model is perfectly analogous to the household transition model, except that in this case there are additional fields in the control_totals DataFrame.  The transition model matches these fields to the agents DataFrame - e.g. if sector_id and home_based_status occur in dset.annual_employment_control_totals, those columns must also exist in dset.jobs.  When control totals are specified e.g. by sector, then the transition model understands to look for differences from year to year for each sector and to sample only those jobs which are in that sector to add as new jobs.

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
```
      sector_id  home_based_status  number_of_jobs
year                                              
2010         11                  0             809
2010         21                  0             507
2010         22                  0            2272
2010         23                  0           19753
2010         31                  0            3100
...
```

The development transition model is a little bit more complicated still.  Here target vacancies are set in the DataFrame "dset.target_vacancies" (which is excerpted below).  Since these control totals are passed as vacancies (which must be met for increasing households and jobs by increasing the number of buildings and thus building square footage), different expressions must be set to compute demands and supply.  In this case, since vacancies are specified by building_type_id, in the supply expression the buildings must also be grouped by building_type_id to which a sum of the "all_units" variable is applied. 

(This model set utilizes the concept of both "residential_units" and "nonresidential_units," the latter of which is computed by dividing the non_residential_sqft in each building by the sqft_per_job for a given building type, which are constants stored in dset.building_sqft_per_job.  "all_units" is the sum of "residential_units" and "non_residential_units."  Using this clever trick vacancy targets can be met with very little overhead.)

The demands array is used to specify multiple expressions which get summed to compute total demand.  In this case, demands are computed for both households and jobs and summed, aligning on building_type_id.  Pandas performs the alignment for us, so as long as each demand as well as supply are all indexed on the same thing - building_type_id in this case - everything works exactly right (isn't Pandas great?!?).

Finally, "size_field" is used to tell the model how much supply it is adding every time it samples a new building and adds it to the building list (the entire supply-demand function is not computed every time a new building is added).  Usually the "supply" expression and "size_field" are closely related, if not the same.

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
```
year               2010   2011   2012   2013   2014   2015   2016   2017  \
building_type_id                                                           
1                 0.068  0.068  0.068  0.068  0.068  0.068  0.068  0.068   
2                 0.093  0.093  0.093  0.093  0.093  0.093  0.093  0.093   
3                 0.095  0.095  0.095  0.095  0.095  0.095  0.095  0.095   
4                 0.063  0.063  0.063  0.063  0.063  0.063  0.063  0.063   
5                 0.063  0.063  0.063  0.063  0.063  0.063  0.063  0.063   
6                 0.066  0.066  0.066  0.066  0.066  0.066  0.066  0.066   
7                 0.063  0.063  0.063  0.063  0.063  0.063  0.063  0.063   
8                 0.074  0.074  0.074  0.074  0.074  0.074  0.074  0.074   
31                0.074  0.074  0.074  0.074  0.074  0.074  0.074  0.074   
51                0.074  0.074  0.074  0.074  0.074  0.074  0.074  0.074   
61                0.068  0.068  0.068  0.068  0.068  0.068  0.068  0.068   
```
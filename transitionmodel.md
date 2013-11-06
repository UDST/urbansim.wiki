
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
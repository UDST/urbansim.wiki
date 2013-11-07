[Location choice models](https://github.com/synthicity/urbansim/blob/master/synthicity/urbansim/locationchoicemodel.py) are like hedonic models in the sense that they are statistical models that are estimated with a dependent and independent variables, but unlike hedonics the outcome variable is discrete rather than continuous.  Statsmodels has a [multinomial logit](http://statsmodels.sourceforge.net/devel/generated/statsmodels.discrete.discrete_model.Logit.html) estimator which is perfect for estimating discrete outcomes like mode choice or tenure choice, but there are a number of nuances and performance problems that make location choice models peculiar, so location choice models are one of the few models that are estimated directly by UrbanSim.  These models are the workhorse of UrbanSim as they can be used to estimate why households, establishments, or even developments choose to locate in certain areas rather than others.

The parameters which are specific to location choice models will be discussed here - view the page on [hedonics](wiki/hedonicmodel) to learn more about the other parameters.

* **table** is the estimation DataFrame which contains the "decision makers" or the agents for which we observe the location decision (in this case, households are making a residential location choice decision - theoretical explanatory variables include accessibility, safety, schools, price, and other amenities).
* **model** is always set to "locationchoicemodel" for location choice models.
* **alternatives** contains the _entire_ set of alternatives from which decision makers are choosing.  If decision makers choose from a subset of alternatives, those results would need to be filtered, but this example makes the simplifying assumption that all alternatives are available.
* **merge** in this case merges alternatives with a second table.  (In this case buildings are considered to be the alternatives which are merged with zones which describe the neighborhood for each building.  The merge thus makes available both building and neighborhood attributes as explanatory variables.)
* **relocation_rates** are used to describe the rate at which agents relocate.  A detailed description of  relocation rates is below.
* **supply_constraint** defines a variable which describes the supply that is available in each of the alternatives.  supply_constraints _must_ use the same index as alternatives as the supply_constraint is used to restrict available choices as agents are simulated to "choose" alternatives.  To make this concrete, here households are choosing buildings; the supply_constraint gives the number of _empty_ residential units  available in each building (i.e. the total number of residential units minus the number of households currently in each building).  supply_constraint is only necessary when simulating.
* **alt_sample_size** defines the size of the sample used in the location choice model.  Location choice models work by including the choice alternative which alt_sample_size-1 randomly sampled alternatives that are used for comparison.  The model is literally looking for differences between the chosen alternative and other possible alternatives, and _only_ differences can be factored into the models.
* **dep_var** is the dependent variable, which in this case is building_id, which is discrete.  The estimation dataset _must_ already have the index of the chosen alternative set in order to perform an estimation.  dep_var should be present in both "table" as well as "alternatives" as this is the "join key" which allows the estimation to identify the chosen alternative for use in estimation.
* **est_sample_size** is used to randomly sample from the decision makers if the dataset is too large to estimate quickly.
* **segment** is the variable(s) on which to segment.  Note that this example uses two fields for segmentation and groups are defined by a hierarchical index.

```
{
  "table": "dset.households",
  "model": "locationchoicemodel",
  "alternatives":"dset.buildings[dset.buildings.residential_units>0]",
  "merge": {
    "table":"dset.fetch('zones')",
    "left_on":"zone_id",
    "right_index":true
  },
  "relocation_rates": {
    "rate_table": "dset.annual_household_relocation_rates",
    "rate_field": "probability_of_relocating"
  },
  "supply_constraint": "dset.buildings.residential_units.sub(choosers.groupby('building_id').size(),fill_value=0)",
  "alt_sample_size": 100,
  "est_sample_size": 10000,
  "dep_var": "building_id",
  "var_lib_file": "var_lib.json",
  "segment": ["tenure","income_quantile"],
  "ind_vars": [
    "average_price",
    "ln_average_income",
    "ln_population_in_range",
    "ln_time_to_downtown",
    "income X average_income"
  ],
  "output_names": [
    "mrcog-coeff-reslocation-%s.csv",
    "MRCOG RESIDENTIAL LOCATION CHOICE MODELS (%s)",
    "res_location_%s",
    "household_building_ids"
  ]
}
```

A note on interaction variables:

It is an important characteristic of choice models that they only differentiate _alternatives_, so any characteristic of the decision maker has to be _interacted_ with the alternatives.  In other words, high income people might prefer (or are not constrained by) high income neighborhoods.  The agents in the location model are merged with the alternatives (in fact each decision maker is merged with 1 chosen alternative and alt_sample_size-1 non-chosen alternatives) so that decision maker variables and alternative variables are present on the same estimation table.  Thus an interaction variable is trivial to compute, like the one below, which interacts the income of the decision maker with the average income of the zone the alternative is located within.

```python
"income X average_income": "(_tbl_.income*_tbl_.average_income).apply(np.log1p)"
```

A note on relocation rates:

Relocation rates are stored in a rate table like the one below for households. The parameters passed to UrbanSim are the "rate_table" which identified the location of the DataFrame shown here and the "rate_field" which identifies a column which contains a simple probability of relocating for a person which meets the criterion set by the other fields.  In this case, UrbanSim uses a naming convention on column headers to do this, where "_max" and "_min" can be appended to a field name which exists in the agents table and the agents which match the filter relocate with the rate specified.  "-1" is used when there is no max or no min.  In other words, the first row below says that age_of_head > 65 and income > 60000 has a rate of relocating of .0034.  Although the file format is a bit convoluted, these rate tables are easy to store, understand, and execute, and have existed in UrbanSim for many years.

```
   age_of_head_max  age_of_head_min  income_max  income_min  \
0               -1               65          -1       60000   
1               -1               65       60000       30000   
2               -1               65       30000           0   
3               65               40          -1       60000   
4               65               40       60000       30000   
5               65               40       30000           0   
6               40                0          -1       60000   
7               40                0       60000       30000   
8               40                0       30000           0   

   probability_of_relocating  
0                     0.0034  
1                     0.0025  
2                     0.0051  
3                     0.0135  
4                     0.0115  
5                     0.0172  
6                     0.0188  
7                     0.0248  
8                     0.0349  
```
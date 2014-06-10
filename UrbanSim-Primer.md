UrbanSim has been an active research project since the late 1990's, and has undergone continual re-thinking, and re-engineering over the ensuing years, as documented in many of the [accumulated research papers](http://urbansim.org/Research/ResearchPapers).  Below is a brief, high-level summary of UrbanSim in only a few paragraphs from a modeling/programmer perspective.  In pseudocode, UrbanSim can be boiled down to a series of models estimated and then simulated in sequence.

```
for model in models:
  model.estimate(model_configuration_parameters)
for i in range(NUMYEARSINSIMULATION):   
  for model in models:
    model.simulate(model_configuration_parameters)
```

The set of models varies among the many UrbanSim applications to different regions, due to the data availability and cleanliness, time and resources that could be devoted to the project, and specific research questions that motivated the projects.  The set of models almost always includes at least the following:

_**Residential:**_<br>
1) **Hedonic Regression** - models that predict real estate prices on different residential building types.<br>
2) **Location choices** - models that predict where different types of households will choose to live, usually segmented by income and sometimes by other demographics.  These models are generally coupled with relocation models to capture the varying rates of relocation by households of different demographics.<br>
3) **Transition models** - Generates new firms/jobs and households/persons to match **control totals** that provide macroeconomic forecasts of the number of jobs by industry sector and households segmented by different demographics.<br>

_**Non-residential:**_<br>
1) **Hedonic Regression** - analogous to the above except for non-residential building types.<br>
2) **Location choices** - models which predict location choices usually segmented by employment sector (usually includes relocation rates).<br>
3) **Transition models** - Also synchronizing the database of firms/jobs with the **control totals** from macroeconomic forecasts of employment growth.<br>

_**Development:**_<br>
Some representation of real estate development must be captured to accurately represent regional real estate markets.  In UrbanSim we have several options for modeling the development process, but most users are now moving to the Pro forma based modeling approach:<br>
A) **Development project location choice models** - the easiest way to represent development is to sample from all recent development projects, estimate a model on where development is currently being located, and find an appropriate location for a given sampled development.<br>
B) **Pro forma based developer models** - taking the perspective of the developer, there models can be used to meet predicted demand while accounting for the predicted rent or sales price for a given submarket in each time period, and comparing these to the anticipated development costs to estimate profitability.  Development will only happen where the predicted rent is high enough to cover costs of construction and a moderate profit, and will occur more-or-less to meet demand based on the location choice models and control totals.  This kind of developer model is highly flexible as it can include accounting for various planning policies including affordable housing, parking requirements, subsidies of various kinds, density bonuses, and similar policies.  Developmenr regulations such as comprehensive plans and zonig provide regulatory constraints on what types of developments and what densities can be considered by the model.<br>

Keep in mind that many other kinds of models can be included in the simulation loop as well.  Travel model outputs are included where possible as they provide many right-hand-side variables to many of the models described above.  Quite simply, any Python script that reads and writes data can be included to help answer a specific research question or to model a certain real-world behavior - models can even be parameterized in JSON or YAML and included in the standard model set an ever-increasing set of functionality will be added over time.
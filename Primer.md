To condense a dozen years of active research to a single wiki page is an impossible task.  I would refer you [here](http://urbansim.org/Research/ResearchPapers) for more information (start with the first paper).  Here's my attempt to summarize UrbanSim in only a few paragraphs from a modeling/programmer perspective.  In pseudocode, UrbanSim can be boiled down to a series of models estimated and then simulated in sequence.

```
for model in models:
  model.estimate(model_configuration_parameters)
for i in range(NUMYEARSINSIMULATION):   
  for model in models:
    model.simulate(model_configuration_parameters)
```

The set of models absolutely varies by implementation due to the data availability and cleanliness, time and resources that can be devoted to the end product, and specific research questions that are desired to be answered.  The set of models almost always includes at least the following:

_**Residential:**_<br>
1) **Hedonics** - models which predict real estate prices on different residential building types.<br>
2) **Location choices** - models which predict where different types of households will choose to live, usually segmented by income and sometimes by other demographics.  These models frequently include relocation models to capture the varying rates of relocation by households of different demographics.<br>
3) **Transition models** - Usually provided as **control totals** from the regional governments which provide macroeconomic forecasts of the number of households segmented by different demographics.<br>

_**Non-residential:**_<br>
1) **Hedonics** - analogous to the above except for non-residential building types.<br>
2) **Location choices** - models which predict location choices usually segmented by employment sector (usually includes relocation rates).<br>
3) **Transition models** - Also provided as **control totals** from the regional government to capture macroeconomic forecasts of employment growth.<br>

_**Development:**_<br>
Some representation of development must be captured to accurately represent regional real estate markets.  These are typically one of:<br>
A) **Development project location choice models** - the easiest way to represent development is to sample from all recent development projects, estimate a model on where development is currently being located, and find an appropriate location for a given sampled development.<br>
B) **Pro forma based developer models** - taking the perspective of the developer, there models can be used to meet predicted demand while accounting for the predicted rent in a given submarket in the city.  In other words, development will only happen where the predicted rent is high enough to cover costs of construction and a moderate profit, and will occur more-or-less to meet demand based on the location choice models and control totals.  This kind of developer model is highly flexible as it can include accounting for various planning policies including affordable housing, parking requirements, subsidies of various kinds, density bonuses, and similar policies.<br>

Keep in mind that many other kinds of models can be included in the simulation loop as well.  Travel model outputs are included where possible as they provide many right-hand-side variables to many of the models described above.  Quite simply, any Python script that reads and writes data can be included to help answer a specific research question or to model a certain real-world behavior - models can even be parameterized in json or yaml and included in the standard model set an ever-increasing set of functionality will be added over time.
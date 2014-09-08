# Price Equilibration Specification

This page will be used to spec out the price equilibration features for @mkreilly but presumably will be useful for all users of UrbanSim so others may weigh in if they would like.  @waddell @jiffyclub in particular might want to follow this discussion.

## Purpose

The purpose of price equilibration is to add functionality so that prices may adjust based on supply and demand factors in regional real estate markets.  As it stands, UrbanSim predicts prices based on definite characteristics of each building - for instance, the changing average income in a given neighborhood or a change in transportation infrastructure.  This does *not* take into account factors such as demand exceeding supply, which is extremely important as this factor can be used to model rising prices in areas where supply is low, which can lead to more feasible development if zoning allows such development.  In general, this module will *raise* prices where demand exceeds supply and *lower* prices where the opposite is true.

## Implementation

This will be an additional feature to the Location Choice Model [predict](http://synthicity.github.io/urbansim/models/statistical.html#urbansim.models.lcm.MNLLocationChoiceModel.predict) method.  The current `predict` method takes a set of choosers and a set of alternatives (where alternatives on the residential side are usually individual residential units) and places choosers into alternatives based on the computed PDF (there is a probability for every empty unit in the region, for every chooser).  The current implementation then does a `np.random.choice` without replacement which is a "first come first serve" choice, which was called `lottery` choices in the OPUS framework.  The technique here is to adjust prices so that the PDF is adjusted until, in principle, the market is cleared and demand doesn't exceed supply anywhere (it's an open research question as to how much the real estate market operates by "lottery" choice or by full "equilibration" - the real behavior is almost certainly between the two).

### Detecting where demand exceeds supply

Given that each agent has a PDF of their choices, detecting where demand exceeds supply is a simple matter of summing the probabilities for each unit across agents.  In fact, this could in principle be run directly at the unit level, and where the sum of the probabilities is greater than 1, prices need to be adjusted up (it is assumed that each location choice model has a price attribute and a negative relationship of price to demand).  

In practice, unit level probabilities are probably too granular - real estate analysis is usually performed for each "submarket" and demand should be summed at the submarket level.  One of the parameters to the predict method should be the definition of submarkets (a mapping of alternatives to submarkets).  Although street nodes is one possibility of submarkets (which would yield high-detail and 226K submarkets), we should probably start with zonal submarkets (1454 submarkets in the Bay Area).  Thus summing the PDF by zone for each chooser results in the aggregate demand for each zone.  This can then be divided by the number of units available in that zone to yield a positive floating point number to indicate the demand for that submarket relative to the supply.  A number of 1.1 would generally indicate that demand is 10% higher than the supply, while a number of .9 would indicate demand being 10% lower than supply.

### Equilibration

Once the relationship of demand to supply is known as described above, excess demand and excess supply must be used to adjust prices.  As described above, it is assumed that there is a column of prices for each location choice model and that the coefficient on price is negative (e.g. agents, all else equal, prefer lower prices).  To use this module, a column must be identified as the "price column" of the alternatives so that the `predict` method can adjust prices on-the-fly.

Here there are a few implementation choices.  Price is potentially also an interaction factor in other columns (e.g. income and price can be interacted to compute different elasticities to price of people with different income levels).  This is not a huge problem if the entire `predict` method is run multiple times, but for performance reasons, it is possible to separate the price column from non-price columns, to precompute the sum of the utility for the non-price columns, and to never change this sum while adjusting only the price column on-the-fly.  To start with, it's probably easier to run the whole predict method multiple times and avoid code complexity at the cost of performance.  This can be reevaluated if performance is simply too slow.

### How much to equilibrate

There are also some implementation choices on how exactly to adjust the prices. There likely exists a way to define an adjustment (Liming's paper?) which optimizes the change in price in order to clear the market (this is likely similar to gradient descent?).  I would propose for the initial implementation to simplify this somewhat and use a more brute force method.  The algorithm takes these parameters

* the max adjustment per iteration
* the max number of iterations
* last year's price multipliers
* a function which maps demand-supply ratios to price multipliers

Essentially each zone has a demand-supply ratio which were computed as described above for each submarket (zone) and these ratios get converted to price multipliers that operate at the same submarket (zone) level.  In fact, the simplest version is probably for the ratios to be used as the multipliers - i.e. where demand exceeds supply by 10%, prices are raised by 10%.  This change in price is probably capped at a maximum adjustment per iteration which is user defined (maybe 10%).  

The algorithm then reruns with new prices (the price column times the price multipliers) and has a new set of demand-supply ratios.  The algorithm can exit on a fixed number of iterations, which caps the adjustment of prices per year at the max number of iterations times the max adjustment per iteration.

## Outcomes

Presumably the price multipliers are stored and carried forward from year-to-year as the starting place for next year's PDF.  These price multipliers are zonal attributes so they can also be mapped for a given year or charted for each zone over the years of the simulation.

The real outcome from the simulation is the impact of the equilibrated prices on development feasibility in the high-demand low-supply areas.  We will need to run a simulation with price equilibration turned on compared to price equilibration turned off and look at the difference in the sum of developed units per zone, especially as contrasted with the map of price shifters described in the previous paragraph.  We should quickly learn if increased prices serve to increase development, or if zoning simply drives up prices in the areas of high demand without increasing feasibility (presumably because zoning restricts denser development even if it would be feasible).  A notebook of these outcomes as maps or charts is also within the scope of this task.

## Open Questions

* Is this primarily for residential/housing or should we implement for non-residential as well?
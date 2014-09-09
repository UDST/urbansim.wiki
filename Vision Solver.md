# Vision Solver First Pass Algorithm

This page will be used to spec out the price equilibration features for @mkreilly but presumably will be useful for all users of UrbanSim so others may weigh in if they would like. @waddell @jiffyclub in particular might want to follow this discussion.

## Purpose

The purpose of this module is to find the policy inputs that yield a desired distribution of development in a region, where policy inputs can include the possibility of fees and subsidies.  The method here should be consistent with related work - https://github.com/synthicity/urbansim/issues/110 - which adjusts prices based on the interaction of supply and demand.  The vision solver needs to work for both residential and non-residential outcomes, but I imagine that its use will be emphasized for development of residential units (rather than commercial floor space).

## Implementation Details

In short, the vision solver takes a subarea of the region, something the size of a zone, a neighborhood, or a PDA (priority development area), and a target for the number of units (and floorspace) that subarea should contain in a future year.  There are a certain number of units (and floorspace) currently in the subarea, and the difference between the amounts is the *target* for development in the subarea.  It assumed is being written to understand development in PDAs in the Bay Area region, of which there are a couple hundred PDAs with a few hundred parcels each.

It should be noted right away that there are a few possibilities that can result from this analysis:

* If the zoning and feasibility are consistent with the target, the model will choose among buildings (presumably weighted based on profitability), to pick the more likely to be built buildings.

There are a number of other cases which being about issues in the model (and the purpose for this module):

* The zoning might be inconsistent with the target, which would essentially create an infeasible solution.  This should be flagged by UrbanSim, but must be corrected by the modeler (e.g. the zoning must be changed to accommodate the target)
* The feasibility of development might be inconsistent with the target.  This would take base year (observed), or simulated (for a future year), or simulated *plus equilibrated* versions of the prices, use them in feasibility, build all the feasible buildings, and still not meet the target.  In this case, subsidies must be applied to meet the target.  This process is rather simple since developments are already sorted based on profitability and the development can be chosen off the stack until the target is met, with the sum of negatively profitable buildings being the subsidy that is required.  (Cross subsidizing unprofitable buildings with profitable ones is a topic of another task, yet to come, which will roughly implement TIF or tax increment financing).

## Visualization of results

The output of this analysis is a set of buildings which can be visualized in UrbanCanvas.  Not only can the planner now see what the rough amount of floor space required to meet the target actually looks like in 3D, but also roughly the set of parcels (with some statistical noise) that might actually be redeveloped in order to meet that target will be the actual buildings seen in the visualization.  This is the real power behind tying together visualization and analysis in this way.

## Diverging paths and open questions

I've intentionally avoided the issue of the 30 year simulation in the description so far as I think there are a few different ways we 


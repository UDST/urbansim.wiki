# Vision Solver First Pass Algorithm

This page will be used to spec out the price equilibration features for @mkreilly but presumably will be useful for all users of UrbanSim so others may weigh in if they would like. @waddell @jiffyclub in particular might want to follow this discussion.

## Purpose

The purpose of this module is to find the policy inputs that yield a desired distribution of development in a region, where policy inputs can include the possibility of fees and subsidies.  The method here should be consistent with related work - https://github.com/synthicity/urbansim/issues/110 - which adjusts prices based on the interaction of supply and demand.  The vision solver needs to work for both residential and non-residential outcomes, but I imagine that its use will be emphasized for development of residential units (rather than commercial floor space).

## Summary

In short, the vision solver takes a subarea of the region, something the size of a zone, a neighborhood, or a PDA (priority development area), and a target for the number of units (and floorspace) that subarea should contain in a future year.  There are a certain number of units (and floorspace) currently in the subarea, and the difference between the amounts is the *target* for development in the subarea.  It assumed that this will primarily be used to understand development in PDAs in the Bay Area region, of which there are a couple hundred PDAs with a few hundred parcels each.

It should be noted right away that there are a few possibilities of this analysis:

* If the zoning and feasibility are consistent with the target, the model will choose amongst buildings (presumably weighted based on profitability), to pick the more likely to be built buildings.

There are a number of other cases which being about issues in the model (and the purpose for this module):

* The zoning might be inconsistent with the target, which would essentially create an infeasible solution.  This should be flagged by UrbanSim, but must be corrected by the modeler (e.g. the zoning must be changed to accommodate the target)
* The feasibility of development might be inconsistent with the target.  This would take base year (observed), or simulated (for a future year), or simulated *plus equilibrated* versions of the prices, use them in feasibility, build all the feasibility buildings, and still not meet the target.  In this case, subsidies must be applied to meet the target.

## Implementation Choices

There are a few implementation choices that are available to implement this sort of functionality. 
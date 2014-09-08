# Price Equilibration Specification

This page will be used to spec out the price equilibration features for @mkreilly but presumably will be useful for all users of UrbanSim so others may weigh in if they would like.  @waddell @jiffyclub in particular might want to follow this discussion.

## Purpose

The purpose of price equilibration is to add functionality so that prices may adjust based on supply and demand factors in regional real estate markets.  As it stands, UrbanSim predicts prices based on definite characteristics of each building - for instance, the changing average income in a given neighborhood or a change in transportation infrastructure.  This does *not* take into account factors such as demand exceeding supply, which is extremely important as this factor can be used to model rising prices in areas where supply is low, which can lead to more feasible development if zoning allows such development.  In general, this module will *raise* prices where demand exceeds supply and *lower* prices where the opposite is true.

## Implementation

This will be an additional feature to the Location Choice Model [predict](http://synthicity.github.io/urbansim/models/statistical.html#urbansim.models.lcm.MNLLocationChoiceModel.predict) method.  The current `predict` method takes a set of choosers and a set of alternatives (where alternatives on the residential side are usually individual residential units) and places choosers into alternatives based on the computed PDF (there is a probability for every empty unit in the region, for every chooser).  The current implementation then does a `np.random.choice` without replacement which is a "first come first serve" choice, which was called `lottery` choices in the OPUS framework.  The technique here is to adjust prices so that the PDF is adjusted until, in principle, the market is cleared and demand doesn't exceed supply anywhere (it's an open research question as to how much the real estate market operates by "lottery" choice or by full "equilibration" - the real behavior is almost certainly between the two).

### Detecting where demand exceeds supply



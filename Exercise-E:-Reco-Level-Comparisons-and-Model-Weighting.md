You should be coming here from the Exercise A split point. 

After running an event selection and creating histograms, there are some reasons why you may not always want to fully extract a cross section before making Data/MC Model comparisons. There are some advantages to making comparisons directly at the reco level which may prove more useful, depending on what you're interested in:

* Avoids model dependence of unfolding
* Allows looking at distributions with difficult unfolding or significantly off-diagonal migration matrices
* Often provides access to finer binning using MINERvA's high statistics
* Constrain Systematics

Of course, there are also some associated downsides with reco level comparisons as well:
* No direct comparisons to the model
* Alternate models need to be reweighted to, or properly pushed back through detector effects (forward folding)

In terms of plotting, this exercise follows the same principles described in [Exercise D](https://github.com/MinervaExpt/MINERvA-101-Cross-Section/wiki/Exercise-D:-Plotting-Your-Results-with-PyROOT), using reco level histograms in place of cross-section histograms. If you haven't taken a look at that page yet, you should do so before continuing. 

## Your task
Your first objective is to add truth categories to the signal events selected in `runEventLoop`. 

Plot your Data/MC comparisons in reco space, yadda yadda, AT THIS POINT COMPARE YOUR PLOT TO THIS SOLUTION PLOT:

Now mess with the reweighting, add whatever weighting you want (provide some guidance on this?)
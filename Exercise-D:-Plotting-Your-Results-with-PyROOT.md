# Exercise D: Plotting Your Results with PyROOT
We're not quite done yet because we don't just publish .root files for other researchers to look at.  We publish **plots**, graphical representations of histograms.  A plot might display only a certain bin range, display multiple histograms together, or split a multi-dimensional histogram into multiple 1D histograms.

We separate _plotting_ from _histogram making_ in MINERvA analyses because plotting is usually a lot faster than the event loop.  Imagine rerunning `runEventLoop` with full systematics just to change the units on your x axis from "GeV" to "GeV/c"!  We produced histograms yesterday, and we've turned them into quick-and-dirty plots during the closure test and warping studies.  But for publication-quality plots, interactive ROOT sessions aren't usually enough.  You might have to worry about:
* Which files you compare
* What exactly is in the axis labels
* Displaying related plots together in a regular grid
* Breaking our systematic uncertainties down into the best possible categories
* Whether the line colors you use are distinguishable to color-blind researchers

We can write **plotting macros** to make our solutions to these problems reproducible and easy to update.  ROOT's interpreter can actually read a series of plotting commands from a file.  But we're going to use **python** to make our plotting macros shorter and easier to debug.

## Useful PlotUtils

## The Example: A Background Breakdown

## Your Task

## Solution
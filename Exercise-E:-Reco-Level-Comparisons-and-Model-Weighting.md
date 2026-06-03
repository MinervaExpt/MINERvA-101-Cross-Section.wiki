You should be coming here from the Exercise A split point. 

After running an event selection and creating histograms, there are some reasons why you may not always want to fully extract a cross section before making Data/MC Model comparisons. There are some advantages to making comparisons directly at the reco level which may prove more useful, depending on what you're interested in:

* Avoids model dependence of unfolding
* Allows looking at distributions with difficult unfolding or significantly off-diagonal migration matrices
* Often provides access to finer binning using MINERvA's high statistics
* Constrain Systematics

Of course, there are also some associated downsides with reco level comparisons as well:
* No direct comparisons to the model
* Alternate models need to be re-weighted to, or properly pushed back through detector effects (forward folding)

This exercise follows the same principles described in [Exercise D](https://github.com/MinervaExpt/MINERvA-101-Cross-Section/wiki/Exercise-D:-Plotting-Your-Results-with-PyROOT), and also begins with the same task described in step 2 of Exercise D (adding truth categories to the event loop), except for the reco-level categories as opposed to breaking apart the cross section. The difference is the focus on the additional task of seeing how truth categories (and the total) shift with additional model re-weighting.  There is some, but less focus on details of plotting. 

## Your task
1. Your first objective is to add truth categories by interaction type to the signal events selected in `runEventLoop` and `Variable.h` and reprocess. In `Variable.h` add an `IntType` histogram using `Categorized<>` that breaks the selected events down by `GetInteractionType()`, with the categories for "QE", "RES", "DIS", and "2p2h", taking up index 0, 1, 2, 3 effectively in an array of histograms. Use the background histograms as an example (search on background). The Categorized container will manage an Other category for us, which will not be empty. Notice, this Categorize thing is just a container to make it easier to move around, update, and loop through a pile of subcategories, you see this strategy a lot in C++ code. In contrast, it would work to instantiate all of them on their own or design a container a different way. The downside is that it abstracts what you are working with and it takes experience to see through the abstraction. _C'est la vie._ Then also in `Variable.h`, instantiate the histogram, and follow through with the `Write` and `SyncCVHisto` parts, all the time following the background histograms example.

2.  In `runEventLoop` you are going to ask what is the inttype and call the `Fill` method. Find the place where the background histograms are done.  Notice it has a `GetCurrent()==2` call to separate the NC from all other backgrounds event by event using information in the Tuple. You need a similar thing. Since these are the signal process, it needs to be above the else in the `if(isSignal)` part, not in the block with the background.  And you need to use the fact that `GetInteractionType()` in the Tuple stores the GENIE version of the interaction type.  Unlucky, the enum / numbering convention changed from MINERvA and GENIE v2 (which originally didn't have the 2p2h type) to GENIE v3, so beware if you switch thinking between the versions for your other work.  In MINERvA's tuples the first four types are 1, 2, 3, 8 QE, RES, DIS, 2p2h when returned from `GetInteractionType()`, which you need to (by hand!) assign to the indexes 0, 1, 2, 3 you put in `Variable.h`. Note through the abstraction class you see and copy from the background example, it is going to use this 0, 1, 2, 3 and the array access [int] syntax for a container to fill the correct histogram.  Recompile, fix typos, recompile again, and run. Open the resulting MC file and see you have five new histograms for each variable. There is a solution branch `Exercise-E-Solution` from which you could find more hints, though it is not identical to what is described above.

2a.  Side note: That 2p2h inttype 8 is a relic of the fact that the 2p2h code was first developed for GENIE v2 and deployed by MINERvA folks. There was not yet an official one assigned, and at the time 8 was the undefined category, so thats what is saved in our Tuples.  The ordering and number of interaction types in GENIE v3 is different and there are more of them. You are not limited to these definitions! You might want to code up effective definitions like breaking Delta and higher RES, or DIS into $Q^2 < 1 \text{ GeV}^2$ (and maybe $1 < Q^2 < 4 \text{ GeV}^2$) and $W > 2 \text{ GeV}$ with the rest some kind of SIS category. Or make a version that is more like NEUT and NUISANCE, which MINERvA typically doesn't do. There is nothing magical about the GENIE categories physics-wise, only that they refer to specific code paths within GENIE. The Tuple contains a nearly complete GENIE event record to support what you want to do, and MAT-MINERvA has some examples of using it.

### Try out a lightweight plotting script

3.  You opened the output file and saw the histograms. At this point, before doing any re-weighting, plot your results with each signal category getting its own curve not stacked on each other. We'll guide you through a minimalist plot without error bands that can be done on the root command line or a simple .C script. Then introduce a maximalist plot that draws from a python script (in this case, a C++ equivalent is easy) in the MINERvA framework but includes the error bands and a ratio section.

3a.  Here is the bare minimum to plot. You could cut and paste these into the root command line environment, but it's better practice to put them in a file you might call plotme.C. or your favorite dummy name. If you are experienced plotting the MC breakdown, you would have done these by inspection like in Example A, except for the POT scale step.
```
{
  // minimum plot script for exercise E

  // set some style parameters, if you don't already
  gROOT->SetStyle("Plain");
  gStyle->SetOptStat(kFALSE);
  gStyle->SetOptTitle(kFALSE);
  gStyle->SetLineWidth(3);
  gStyle->SetHistLineWidth(3);
  gStyle->SetHistLineWidth(3);
  //gStyle->SetMarkerStyle(7);
  gStyle->SetLabelSize(0.05,"xyz");
  gStyle->SetTitleSize(0.05,"xyz");
  gROOT->ForceStyle();
  
  // open the files
  TFile *fdata = new TFile("runEventLoopData.root");
  TFile *fmc = new TFile("runEventLoopMC.root");
  
  // get the POT to scale the MC to the data
  double mcPOT = ((TParameter<double>*)fmc->Get("POTUsed"))->GetVal();
  double dataPOT = ((TParameter<double>*)fdata->Get("POTUsed"))->GetVal();
  
  // get the subset of histograms and draw each one
  PlotUtils::MnvH1D *pTmu_data = (PlotUtils::MnvH1D*)fdata->Get("pTmu_data");

  // draw the data
  pTmu_data->Draw("E");
  pTmu_data->GetXaxis()->SetTitle("reconstructed muon transverse momentum (GeV/c)");
  pTmu_data->GetYaxis()->SetTitle("events per bin (not scaled by width)");

  // draw the MC histograms
  PlotUtils::MnvH1D *pTmu_mcdata = (PlotUtils::MnvH1D*)fmc->Get("pTmu_data");
  pTmu_mcdata->Scale(dataPOT/mcPOT);
  pTmu_mcdata->SetLineColor(kRed+2);
  pTmu_mcdata->Draw("HIST SAME");

  PlotUtils::MnvH1D *pTmu_inttype_QE = (PlotUtils::MnvH1D*)fmc->Get("pTmu_inttype_QE");
  pTmu_inttype_QE->Scale(dataPOT/mcPOT);
  pTmu_inttype_QE->SetLineColor(kOrange+8);
  pTmu_inttype_QE->Draw("HIST SAME");
  
  PlotUtils::MnvH1D *pTmu_inttype_RES = (PlotUtils::MnvH1D*)fmc->Get("pTmu_inttype_RES");
  pTmu_inttype_RES->Scale(dataPOT/mcPOT);
  pTmu_inttype_RES->SetLineColor(kBlue+2);
  pTmu_inttype_RES->Draw("HIST SAME");

  PlotUtils::MnvH1D *pTmu_inttype_DIS = (PlotUtils::MnvH1D*)fmc->Get("pTmu_inttype_DIS");
  pTmu_inttype_DIS->Scale(dataPOT/mcPOT);
  pTmu_inttype_DIS->SetLineColor(kGreen+3);
  pTmu_inttype_DIS->Draw("HIST SAME");

  PlotUtils::MnvH1D *pTmu_inttype_2p2h = (PlotUtils::MnvH1D*)fmc->Get("pTmu_inttype_2p2h");
  pTmu_inttype_2p2h->Scale(dataPOT/mcPOT);
  pTmu_inttype_2p2h->SetLineColor(kOrange+1);
  pTmu_inttype_2p2h->Draw("HIST SAME");

  PlotUtils::MnvH1D *pTmu_inttype_OTH = (PlotUtils::MnvH1D*)fmc->Get("pTmu_inttype_OTH");
  pTmu_inttype_OTH->Scale(dataPOT/mcPOT);
  pTmu_inttype_OTH->SetLineColor(kGray+1);
  pTmu_inttype_OTH->Draw("HIST SAME");

  PlotUtils::MnvH1D *pTmu_inttype_BKG = (PlotUtils::MnvH1D*)fmc->Get("pTmu_background_NC");
  pTmu_inttype_BKG->Scale(dataPOT/mcPOT);
  pTmu_inttype_BKG->SetLineColor(kGray+2);
  pTmu_inttype_BKG->Draw("HIST SAME");
  
}
```

3b.  The result should look similar to the upper panel below, but without a legend, MC stat-only error band, or ratio panel. If you are experienced with adding those, perhaps because you have a similar script of your own design, go ahead and do so. Look back at the script and notice two things. All these abstracted containers got saved to the root file as MnvH1D containers which contain a CV universe and possibly multiple systematic universes. Accessing the CV universe (the [0] index universe) only requires a syntax identical to any `TH1D`.  Second, notice that the MINERvA framework saved into the output files the accumulated protons on target (POT), which is the measure of beam delivery for both the data and the MC. Five lines of code create a normalization factor from the two saved quantities and additional lines scale the MC histograms to the data POT. This is an absolute minimum step to compare MC to data. Typically when you run over a whole playlist, there is about 4x POT in the MC compared to data.  With just five files of each, its about 8x the MC.

3c.  Save a copy of this plot to some name that conveys default configuration `c1->SaveAs("defaultPlot.png");` so you can compare a plot you make later after applying some cross section weights with a different name.

[[pTmuRecoComparisonNotStacked.png]]

### Try out a heavyweight plotting script

This section will guide you to modify a stacked plot (not like the one above) that is already at your fingertips.  If you want to skip this part and simply be handed a working, unstacked-plot (like the one above) that already works, navigate git-hub to find recoSignalCurves.py in the Exercise-E-Solution branch.  In the end, they will both look similar, except for the choice of stacked or not.

4.  Before playing with weights, lets play with and modify a MINERvA plotting script that includes back end code that you won't see that will draw the MINERvA universe error bands. Grab a copy of `<path to code>/MINERvA-101-Cross-Section/backgroundStack.py` into your doc running directory and rename int `inttypeStack.py`. If you did [Exercise D] rather than skip to Exercise E, you already saw this script in action. About 80% of the script is formatting and preparing histograms and scale factors like above, we only need to modify a small part.  

Five simple(?) changes. Edit it first and foremost to pick up the inttype histograms, simply change background to inttype the one place it appears, see that it's in a loop over the different inttype's. Now fundamentally which of the various histograms from the file get displayed in a signal/background histogram is different than we want for our new inttype MC breakdown. So change `signalHist = mcFile.Get(var + "_selected_signal_reco")` to `+ "_data"` and comment out the lines `mcStack.Add(signalHist.GetCVHistoWithError().Clone())` and `dataHist.AddMissingErrorBandsAndFillWithCV(mcFile.Get(var + "_selected_signal_reco"))` with a pythonic leading `#`. Finally, the background plot was shown on log scale, but we will be happier with linear scale for this physics view: search and comment out the `SetLogy` line and also change `mcStack.SetMaximum(mcTotal.GetMaximum() * 10)` to `* 1.2`. Oh, and the script left off the X axis title, find where the `Yaxis` title is set and add one line `ratio.GetXaxis().SetTitle("reconstructed muon transverse momentum pT (GeV)")`

4a.  Now `python inttypeStack.py` or if you have multiple pythons on your system, call the right one, such as `python3.12 inttypeStack.py`. See the FAQ at the bottom of [Exercise D] about python fuss if you are getting errors. This one saves a .png outright, so you need to display or open it appropriate to your system. And rename the final one when everything seems to be working, like you did with the simple script, so that you can rerun with a modified cross section model later. Not sure a stacked plot is my favorite for this, but it should have the same content as the simpler plot, and more.

### Add some weights

5.  Now, it's time to add some weights. This section will have you implement one from a function call in the MINERvA framework and two from weights stored directly in the Tuple, and one hard-coded and arbitrary normalization. MINERvA uses both the former two, with the tuple-based ones almost exclusively GENIE uncertainty weights like you might today get from GenieReweight or nusystematics. One can abstract this into a separate function to manage lots of weights, but to stay simple let's put these directly into runEventLoop for now. Find the line `const double weight = ...` and make space above it for the following code block with just seven active lines. Notice which loop it is in.
```
        double extraweights = 1.0;
        // two big weights saved in the Tuple as seven-element arrays, GENIE-style
        // array element index 4 is the +1 sigma weight for each event
        double weightMaCCQE = universe->GetVecElem("truth_genie_wgt_MaCCQE",4);
        double weightMaCCRes = universe->GetVecElem("truth_genie_wgt_MaRES",4);
        // a gratuitous scale factor weight set to +20%
        double weightDIS = 1.0;
        if(universe->GetInteractionType()==3)weightDIS = 1.2;
        double weightLowQ2Pion = myLowQ2PiWeighter->getWeight(universe->GetQ2True()*0.000001,"JOINT");
        // and if you want, search and comment out the MnvTune1 LowRecoil2p2h weight emplace line. 
        if(true)extraweights *= weightMaCCQE * weightMaCCRes * weightDIS; 
```

Not done yet. In that very next `const double weight = ` line, multiply by extraweights so that they are applied for the rest of the code block. Need two more additions, because this example calls the MINERvA empirical low $Q^2$ pion reweighter (https://arxiv.org/abs/1903.01558) in the most raw way possible, requiring a header file and a constructor outside the loop. Up in the `#includes` add `#include "weighters/LowQ2PiReweighter.h"` and in the `LoopAndFillEventSelection` section, right before "Starting MC reco loop" instantiate the class with `PlotUtils::weightLowQ2Pi *myLowQ2PiWeighter = new PlotUtils::weightLowQ2Pi();`. Notice a funny thing, the `Q2True` has a unit conversion from $MeV^2$ to $GeV^2$. Even though they are not used in this example, most of these weight functions have a wrapper function that knows MINERvA's tuples are in MeV units for historical reasons, but weighter calculations and most MINERvA output should be in GeV units. Secondly, this style of calling a weighter (including the unit conversions) is probably what you would do if you were designing and testing your own cross section weighter or porting one from another experiment, even though we are calling one already in the MINERvA framework.  The MINERvA framework also has wrapper functions so these weights can be loaded into a container and managed within loops, which your personal development weight would not have at first. The external package nusystematics is also effectively a wrapper function for simpler weight calculators like we are calling here.  

For good measure and to make it one of every type of cross section weight, how about we turn OFF one of the MINERvA Tune v1 weights.  Search the `runEventLoop` code for the emplace line with a 2p2h weight in it, and comment it out.

Compile and rerun. Then replot with either or both of the plotting tools above and compare to the previous plot(s) you had saved.  

See that the total MC and most of the individual lines are now substantially higher than they were before. We changed each of the four main interaction types in one way, and the resonances in two ways. If it's too hard to see in the plot, you can print out some inttype histogram `GetBinContent()` to confirm the contents changed. Because this is an inclusive event rate distribution in a simple variable, I've chosen straightforward (and large) cross section weights, and not picked FSI, energy scale, or Geant4-related hadron weights. One could create a more sophisticated plot that puts the original MC and the modified MC on the same plot, with ratios and all that, then look deeper at the effect of the weights one at a time. Is there a weight you want to try out special that you think MINERvA already has? Ask your instructor how to find it in a Tuple branch or a MAT-MINERvA function.

Don't forget to disable or comment out these lines if you want to go back to the original tune.

6. It was advertised the heavyweight plotting script could display the full multi-universe error bands on the MC. But in our case, we turned them off to save processing time. Since this is the end of the tutorial, how about turning the systematics back on and rerunning while you ask questions and join any remaining discussion.  In the doc directory where you run, you just need to `unset MNV101_SKIP_SYST`.  (Need to unset, won't work to set it to 0 until we patch one thing.)

7. This is the end of the tutorial. Things you might do on your own: expand to use a whole playlist or all playlists, add a different inclusive variable to pZmu and pTmu, add different weights and unfold (warping tests) to see if you get the same answer, or put the reco distributions into a chi2 test. From here you can design (with the help of Ph.D. student and PostDoc code examples in the MINERvA git area) your analysis of interest.



## debris from editing the wiki, will be deleted or incorporated above

You can add any weights you wish, which will change the populations in both the selected event histograms and the interaction type histograms. We recommend that you make sure it applies to one of the signal categories and makes a shape change, though messing with backgrounds could be interesting/nothing stops you from doing whatever you like.
   * Note that you do not have to keep your binning (or even the variable) the same! This binning was optimized for unfolding in pT, but it is possible that features from your new model are only visible if you change the binning/variable. 
   * There is no complete solution for this part of the Exercise, as you can choose any re-weighting you wish. But, assuming your weights have an effect, re-making the plot from Step 2 should result in a different distribution than before.

## The Solution
The code necessary is available in the `Exercise-E-Solution`. It has all of the code needed to form the categorical breakdown of the signal categories at the reconstruction level, as well as the plotting script `recoSignalCurves.py`.
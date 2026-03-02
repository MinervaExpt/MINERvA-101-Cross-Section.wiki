**Under Construction: We're updating this to better match new details from MINERvA's more recent approaches, and to better serve the purposes of the Open Data Product. This will still give a good idea of how MINERvA validates its results, with the updates coming to only better serve that purpose.**
 
## Why do we need a closure test? 
* “You must not fool yourself, and you are the easiest person to fool" -Feynman 
* The closure test gives the collaboration confidence that your cross-section script is correctly working and doesn't have any lurking bugs giving bad results. This is done by showing that your differential cross-section results are equal to an external MINERvA cross-section script where both differential cross-sections are based on your signal definition.  For this exercise, the closure test is performed by comparing the simulation (GENIE Minerva-v1 tune) differential cross-section produced by `ExtractCrossSection` (pretending it's your personal method) to the simulation (GENIE Minerva-v1 tune) differential cross-section produced by `GENIEXSECEXTRACT` (MINERvA's standardized method). 

## How to Perform the Closure Test
The actual closure test consists of:
1. Extract a cross section **treating the MC as the data too**
2. Extract a cross section with a GENIEXSecExtract-derived executable
3. The ratio must be flat and within 0.1% of 1

Unfortunately, this rarely works on your first few tries.  So far, GENIEXSecExtract is completely independent of your analysis signal definition, so discrepancies between signal definitions are common.  Our machinery for dealing with the flux also got much more complicated when we realized that the Medium Energy era flux delivered was not what we planned for.  There are 3 more steps you can do to help isolate problems in your analysis' closure test.  Most analyzers start here in practice:
1. Efficiency numerator = unfolded MC-treated-as-data
2. Efficiency denominator = `pT_xsec_evRate`
You can also check that MC selected signal in reco variables = projection of migration matrix onto reco axis.

Refer also to [Ben's MINERvA Closure Guide](https://minerva-docdb.fnal.gov/cgi-bin/sso/ShowDocument?docid=30655) for a bit more detail on what specifically is being plotted and compared in these tests.

## Interpreting Closure Tests
* This is the step you show to the whole collaboration to show that your analysis closes.  You could skip straight to this step and maybe even succeed if you're lucky.  But you'd have a lot of debugging to do if you failed.  Most analyses do fail step 2 the first time they try to run it.
* Shape differences might mean:
    1.  Signal definitions are not identical
    2. Unfolding is not closing
    3. Your "MC bkg" subtraction is not correct
* Normalization issues will come in a few varieties
    1. your fiducial volumes in the analysis and GXSEC aren't identical
    2. you used the wrong flux
    3. you used the wrong number of planes for the number of targets
    4. Wrong splines (would be a small effect I suspect)

## Your Task
Verify that the `main` branch of this tutorial passes the closure test:

```
#from opt/build...
cd ../../MINERvA-101-Cross-Section
git checkout main
cd ../opt/build
make install #Build the main working copy again
```

You might recognize these steps from the beginning of exercise A.  In general, when I ask you to move to a different **git branch**, you need to do this.  Updating the code doesn't update the programs!

* From the Event Rate step you should have produced an MC root file, with this root file you want to extract a cross-section using ExtractCrossSection , by running this command `ExtractCrossSection 1 runEventLoopMC.root runEventLoopMC.root`
* You want to now use `GENIEXSECEXTRACT` to extract a cross-section to compare too. In the /test directory you run `runXSecLooper MAD_minervame1A_MC_xrd.txt #Only argument is the MC playlist file you made/found in Exercise A`
* Once you have two root files, one from runXSecLooper (GENIEXSECEXTRACT) and the other from ExtractCrossSection (Your cross-section script) you want to check that they produce the same result (to about 0.1%) the easiest way to do this visually is to make a ratio plot of the cross-sections. Typically, you'll use your own plotting scripts and make "pretty plots", but you can also do this quickly by using Root interactively. 
    * First you want to open root with two  attached root files, this can be done by `root -l file1.root file2.root`  
    * Next you want to make a histogram object so you can perform operations on it. The Root files are label as _file0, _file1, ...
    * These objects(_fileN) are TFiles and you can perform c++ operations just as in a script
    * From each object you want to get the histogram (MnvH1D) that is the cross-section and take the ratio and draw() it! 
    * you can look here,  https://root.cern.ch/doc/master/classTH1D.html or here  https://cdcvs.fnal.gov/redmine/projects/minerva-sw/repository/entry/AnalysisFramework/Ana/PlotUtils/PlotUtils/MnvH1D.h to see the c++ operations for the histograms.

## Solution
* to make ratio interactively
> *  `_file0->cd()`
> *  `auto denominator = (PlotUtils::MnvH1D*)(gDirectory->Get("nameofhist1"))`
> *  `_file1->cd()`
> *  `auto numerator = (PlotUtils::MnvH1D*)(gDirectory->Get("nameofhist2"))`
> * `numerator->Divide(numerator, denominator)`
> * `numerator->Draw("HIST")`


## Bonus: Debugging with the Closure Test
I've broken `runEventLoop` in subtle ways on branch `Exercise-B-Bonus`.  If you check out that branch and attempt the closure test, you should get plots like this:
[[brokenClosureTest.png]]

Use the debugging closure sub-steps and compare `runXSecLooper` to `runEventLoop` to see if you can fix this analysis.  This is more like what happened to me the first time I tried to run the closure test.  To see the solution, learn to use `git diff` across branches and compare to `main`.

### Next: [[Exercise C: Warping Studies]]

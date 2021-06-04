## Why do we need a closure test? You want to dot your i's and cross your t's for the MINERvA Collaboration. The closure test gives the collaboration confidence that your cross-section script produces a signal definition that is equal to an external MINERvA script. 

## Step 1a
* Create a text file with the paths to each MC root files - that is practice your vim and terminal command skills.
I do something like `ls <path> > filenameMC.txt` then  I add the full path to each line using visual mode in vim. 
* From the Event Rate step you should have produced an MC root file, with this root file you want to extract a cross-section using ExtractCrossSection ,  by running this command `ExtractCrossSection 1 runEventLoopMC.root runEventLoopMC.root`

## Step 1b
* You want to now use `GENIEXSECEXTRACT` to extract a cross-section to compare too. In the /test directory you run `runXSecLooper MCTextFile.txt`

## Step 1c

## Step 2
This is the step you show to the whole collaboration to show that your analysis closes.  You could skip straight to this step and maybe even succeed if you're lucky.  But you'd have a lot of debugging to do if you failed.  Most analyses do fail step 2 the first time they try to run it.

## Your Task

## Solution

### Next: [[Exercise C: Warping Studies]]
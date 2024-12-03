This framework is used to create shape-based datacards and to estimate the limits for different signal models. **All the scripts can be found [here](https://github.com/aman0404/Zprime-Dilepton/tree/main/limit_calculation).**

To simplify the explanation, let's divide this task in three parts:

1. Creating datacards
2. Estimating the observed and expected limits
3. Plotting the limits 

Before running the framework, one needs to set up the recommended CMSSW release and combine framework. Please follow the instructions [here](https://github.com/aman0404/Zprime-Dilepton/tree/main/limit_calculation#readme) to set up the tool. 

***
### Creating datacards

The datacards are created by just reading the signal region output histograms for different backgrounds, signals and data. The functionality to create datacards is pretty straightforward and is described below in detail. 

For this analysis, the events are divided into different b jet final states (0b, 1b, and 2b) and in pseudorapidity regions (BB and BE). These categories are present in dimuon and dielectrons channels. In addition to this, the events are divided in different data-taking years such as 2016pre, 2016post, 2017 and 2018. Therefore, the datacards are created for each of these categories per channel. The datacards are shape-based datacard and the final fit variable is dilepton invariant mass distribution. Therefore, in the last step of the analysis, the dilepton mass distributions for data and all the contributing backgrounds with their systematic uncertainties are stored in per data-taking year, per b jet multiplicity, and per BB/BE region. 

For example, these root files are named as 0b_bb_2018.root and so on. The `createInputs.py` [here](https://github.com/aman0404/Zprime-Dilepton/blob/main/limit_calculation/createInputs.py`) script reads these root files and create histograms with desired binning and different systematic uncertainties.

The `createHistogramsCI` function creates input histograms for constructive interference in bbll signal, where no special treatment to signal model is performed.  The same function is used to create input histograms for datacards in bsll signal.

The `createHistogramsIntCI` function creates the input histograms to estimate the limits for destructive interference in bbll signal, where a bit different methodology based on the [physics model](https://cms-analysis.github.io/HiggsAnalysis-CombinedLimit/part2/physicsmodels/#signal-background-interference). In this physics model, three terms are needed to estimate the limits when there is interference between signal and background.

* Pure signal term (S)
* Pure background term (B)
* Pure interference term  (I)

In our analysis, the signal sample for destructive interference consists of SM DY component besides the signal and the interference terms to get the total positive cross section for higher lambda values where interference term becomes dominant. Therefore, these terms are produced in the following way:

* Pure signal term = [Destructive signal (Signal + interference + LO DY) + Constructive signal (Signal + interference) - DY]/2
* Pure background term =  SM DY produced at LO with same signal mass-bins as input signal samples
* Pure interference term  = Destructive signal (Signal + interference + LO DY)  - LO DY + NNLO DY

Therefore, the datacards are produced with these input histograms for the destructive interference samples and are used as an input to the physics model mentioned above while estimating the limits. 


The `createSingleBinCI` function is used to create datacard inputs above a certain mass threshold where the output mass histograms are above a certain mass threshold and are used to estimate limits as a function of mass threshold. 

Finally, all these functions are called in this main script `runInterpretation.py`. To produce datacards for the dimuon channel, `cfgs/scanConfiguration_mumu_2LB.py` is used to define the choice of signals and choice of channels. Similarly, to create datacards for dielectron and combination of dimuon and dielectron channels, the choice of signals and other parameters can be made in `cfgs/scanConfiguration_elel_2LB.py` and `cfgs/scanConfiguration_elmu_2LB.py`. For example, to write datacards for 


To create datacards for the dimuon channel,

`python3 runInterpretation.py -c mumu_2LB -t dimuon_zeroB --BBLL -w`

where `-t` adds a tag to datacard directory name, `-c` is to choose dimuon channel (mumu_2LB)  or dielectron channel (elel_2LB) or combination of both (elmu_2LB). `-w` label is used if one needs to create datacards but not submitting the jobs for limit calculations.


In case of destructive interference and creating datacards to be used for physics model, `--is_int` label is used.

`python3 runInterpretation.py -c mumu_2LB -t dimuon_zeroB --BBLL -w --is_int`


To create datacards above a certain mass threshold, `--singlebin` label is added with `-m` label to define the mass cut.

`python3 runInterpretation.py -c mumu_2LB -t dimuon_zeroB --BBLL -w -m 1900 --singlebin`


The datacards will be written in `dataCards_mumu_2LB_dimuon_zeroB` directory for the selected channels.

***
###  Estimating the observed and expected limits

The limits for this iteration of the analysis are computed with `MarkovChainMC` method. The main parameters that go as an input in the Markov Chain integration are number of tries (`--tries`), number of iterations (`--i`) and number of burn-in steps (`--b`).  We set the burn-in steps to default. The other two parameters are defined in channel specific configuration files [here](https://github.com/aman0404/Zprime-Dilepton/blob/main/limit_calculation/cfgs/). For example, `numToys` actually sets the number of tries in the calculations and is optimized to the value 10. The limit calculation is extremely sensitive to number of iterations which is set using `numInt` variable and is optimized to the value 3M. This number increases as the number of channels increases. Therefore, while running a single channel for testing purposes, this value can be set to a lower value such as 500k or 1M.


The expected limits are estimated running a set of toys (500). Therefore, the limits cannot be run locally. The framework has a functionality to submit `slurm` or `crab` jobs to estimate the limits. Below are some examples of such cases.

To run expected limits for BBLL signal model,

`python3 runInterpretation.py -c mumu_2LB -t dimuon_zeroB_exp --BBLL -e -r  -s --nToysExp 500 &> runInterpretation_mumu_bbll_ZeroB_exp.log`  

where `-e` label defines the expected limits case and `-s` label submits the slurm jobs at Purdue nodes.  The log file will keep track of any errors for debugging purposes. One can drop this, if not needed.

To submit these jobs at crab, replace `-s` label with `--crab` label. 

Similarly, to run observed limits for BBLL signal model, 

`python3 runInterpretation.py -c mumu_2LB -t dimuon_zeroB_obs --BBLL -r  -s &> runInterpretation_mumu_bbll_ZeroB_obs.log`

In case of estimating limits above a certain mass threshold, `-m XXXX` and `--singlebin` is added to the above command lines.

If the limit jobs are submitted through slurm, the output will be written in the same local folder. If the jobs are submitted through crab, the jobs will be written in Purdue EOS directory. Therefore, one needs to copy those files locally to plot the limits. To copy the files locally, one can use [these scripts](https://github.com/aman0404/Zprime-Dilepton/blob/main/limit_calculation/v2_copy_crab_files.sh). Once the files are copied locally, the outputs from different toy runs (in case of expected limits only) can be merged together in single output file using the following script.

For expected limits only:

`python3 createLimitCard.py -c mumu_2LB -t dimuon_zeroB_exp --BBLL --exp --merge`

*** 
### Plotting the limits 

Before plotting the limits, a txt file is generated from the output limit trees. To create the txt card file for the expected limits:


`python3 createLimitCard.py -c mumu_2LB -t dimuon_zeroB_exp --BBLL --exp`

To create the txt card file for the observed limit trees:

`python3 createLimitCard.py -c mumu_2LB -t dimuon_zeroB_obs --BBLL`


This will read results_mumu_2LB_dimuon_zeroB_exp and results_mumu_2LB_dimuon_zeroB_obs folders and will create txt files in the `cards` folders.

To plot the limits as function of cross section times branching ratio vs Lambda (the energy scale), `makeLimitPlotCI.py` script is used. 

`python3 makeLimitPlotCI.py -c mumu_2LB -t dimuon_zeroB_exp --BBLL --smooth --obs cards/BBLL_limitCard_mumu_2LB_Obs_m1000_m1900_negRL_3M_obs_singleBin_combB_negRL.txt --exp cards/BBLL_limitCard_mumu_2LB_Exp_m1000_m1900_negRL_3M_exp_singleBin_combB_negRL.txt`

The same functionality is used for BSLL signal model.

For the destructive interference, the limits are estimated above a certain mass threshold and are plotted as a function of signal strength using `makeRLimitPlotCI.py` script. The exclusion point or lower limit on Lambda is then estimated when signal strength is equal to 1.

***

Please note that the numInt parameter is optimized by scanning values from 500k to 5M, and the operating point is chosen where the limits saturate and no longer vary. Similarly, --rMax is chosen by taking the value three to five times the expected limit.   
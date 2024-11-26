## General description

The framework is written with COFFEA package and uses NANOAODSCHEMA or `coffea.nanoevents` to read and analyze events. The analysis is performed in mainly three steps, which include analyzing nanoevents, creating histograms and plotting the output histograms. The following workflow diagrams lists the major steps in the analysis.

![](https://github.com/aman0404/Zprime-Dilepton/blob/main/Flowchart_analysis_workflow.png)


### Important message
The instructions to setup the conda environment to run this framework are listed [here](https://github.com/aman0404/Zprime-Dilepton/wiki/Installation).
For debugging purposes or to run over few events, one may not need a dask cluster. In case this is big run, please follow [these instructions](https://github.com/aman0404/Zprime-Dilepton/wiki/Job-parallelization) to setup dask cluster on hammer. 

To setup the dask cluster on Analysis Facility, please follow these [instructions](https://analysis-facility.physics.purdue.edu/en/latest/guide-dask.html). 

Make sure to change the `global_path` in each of the following files to save your output at a desired location.

***

### Configuration files
A detailed description of the options in each configuration file can be found in the [Configuration files page](https://github.com/aman0404/Zprime-Dilepton/wiki/Configuration-files).

### Object level selections and corrections

The main analysis code can be found `processNano` [folder](https://github.com/aman0404/Zprime-Dilepton/tree/main/processNano). The analysis selections and output is defined  `dimuon_processor.py` and `dielectron_processor.py`. The object level selections or related variables are defined in `muons.py`, `electrons.py` and `jets.py`. Weights and scale factor handling is defined in `weights.py`. Some mathematical functions such as four vector, deltaR, bbangle etc are defined in `utils.py`. 

A brief description of each of these modules is provided [here](https://github.com/aman0404/Zprime-Dilepton/wiki/NanoAOD-analysis).

*** 

### 1. Running the first step

To run the first step which is analyzing the nanoAOD files, the `run_nanoProcessing.py` file is used. All the necessary libraries and output path is listed in this file. The data, bkg and signal samples are listed in this file. One can choose to run over any number of samples and make a selection in this file. To run over a specific year, `--year XXXX` argument can be passed. Similarly, `--label` defines the output directory. `--chunksize` defines the number of events to run with. This is used primarily for testing or debugging the code. `--maxchunks` defines the number of files per dataset to run on. To run for dimuon selections, ``--channel`` can be set to mu and for dielectron selections, it can be set to el. Note that this is for running dimuon and dielectron with signal region and DY control region. 

To run ttbar emu control region, a different processor or script is used, named as `emu_processor.py` in the processNano. Therefore, to run emu control region, ``--channel`` can be set to emu. To run fake dimuon in signal region, ``--channel`` can be set to fake_mu and for fake dielectron in signal region, ``--channel`` can be set to fake_el.

Note that this step doesn't delete already existing files. Therefore, if you are rerunning, make sure delete the output from the previous step.

To run with 10 events in one file of 2018 DY MC:

`python3 run_nanoProcessing.py -mch 1 -ch 10 -y 2018 -l testing_DY_MC_2018 -cl mu` 

### Output

The output of this initial step is stored in pandas dataframe format and is written in `.parquet` files which can be read with `pandas` or `dask` dataframe. The output parquet file will be written in the `depot` or the given path in `testing_DY_MC_2018/stage1_output/DYJets/` directory.

***

### 1.1 Training the DNN 
The analysis applies an additional selection based on DNN score in 1b and 2b channels. The DNN is trained to suppress ttbar-like events using different kinematic variables. More details on the training, testing and evaluating the DNN can be found at the [DNN wiki page](https://github.com/aman0404/Zprime-Dilepton/wiki/Training-the-DNN).

***

### 1.2 Getting the response matrices for TUnfolding

Once the output from the first step is ready and the DNN is trained, the parquet files can be read using `pandas` library to create any sorts  of histograms. The complete instructions to produce 2D response matrices can be found at the [response matrices wiki](https://github.com/aman0404/Zprime-Dilepton/wiki/Getting-the-response-matrices). Different response matrices are generated for different b jet multiplicity channels and pseudorapidity categories (BB and BE) per data-taking year. 

***

### 1.3 Unfolding and closure tests
The unfolding procedure is performed with ROOT TUnfold package. In this procedure, we read the reco-level mass distributions for different channels per data-taking year and correct them for bin-by-bin migration effects using the response matrices. All the unfolding scripts can be found [here](https://github.com/aman0404/Zprime-Dilepton/tree/main/misc_scripts/unfolding). Please note that these scripts are for 2018. Update the scripts to read other data-taking years. 

To unfold the DY+jets MC distributions, the reco-level mass distribution from DY+jets MC is used. To unfold data, we subtract all non-DY+jets backgrounds from data and unfold the resulting mass distributions. Since in the response matrix, the gen-level information is on Y-axis, we use ``kHistMapOutputVert`` . The systematic uncertainties affecting the mass distribution are muon mass scale, muon momentum resolution, muon reconstruction, and electron energy scale. As explained in the previous section, alternate response matrices are generated corresponding to these systematic effects and are passed at the unfolding step using ``AddSysError`` function. The resulting error matrix is then read and the systematic error information is stored as 1D histograms in the output root files. The chi2 (a.k.a bottom-line) test is performed to validate the unfolding procedure using the ``Chi2Test`` function and can be found in the same scripts. The gen-level mass distribution is stored in the output root files to perform the closure test, in which the unfolded mass distribution is compared with the gen-level mass distribution and the ratio of the two is expected to be unity. The scripts to run the closure test can be found [here](https://github.com/aman0404/Zprime-Dilepton/tree/main/misc_scripts/unfolding). It is important to perform these checks for all b jet categories and pseudorapidity regions.

***

### 1.4 Plotting the flavor ratio

Once we get the unfolded mass distributions, the distributions are corrected for detector acceptance and efficiency differences in dimuon and dielectron channels by comparing the unfolded distributions and getting a normalization factor from 200-400 GeV mass range. To plot the ratio of unfolded mass distributions, please run this [script](https://github.com/aman0404/Zprime-Dilepton/blob/main/misc_scripts/unfolding/fratio_mc_bb.C). The data and DY MC curves are fitted with polynomial of degree 0 from mass 200-400 GeV to get the normalization factor for data and DY MC. Please note that the normalization factor is different for different b jet channels and pseudorapidity regions. To get the combined flavor ratio, the unfolded distributions can be added to extract the combined normalization factor.

Once this normalization factor is determined, divide the entire unfolded distribution with this for data and MC separately. This has been used in [these](https://github.com/aman0404/Zprime-Dilepton/blob/main/misc_scripts/unfolding/v3_sys_band_fratio_double_bb.C) plotting scripts. Here are plotting scripts to get different version of plots:

[v3_sys_band_fratio_double_bb.C](https://github.com/aman0404/Zprime-Dilepton/blob/main/misc_scripts/unfolding/v3_sys_band_fratio_double_bb.C) , [v4_sys_band_fratio_double_bb.C](https://github.com/aman0404/Zprime-Dilepton/blob/main/misc_scripts/unfolding/v4_sys_band_fratio_double_bb.C), and [golden_sys_band_fratio_double_bb.C](https://github.com/aman0404/Zprime-Dilepton/blob/main/misc_scripts/unfolding/golden_sys_band_fratio_double_bb.C).

***

### 1.5 Plotting the acceptance times efficiency

The files with acceptance cuts and ID and trigger efficiency cuts are produced with [dielectron_eff_processor.py](https://github.com/aman0404/Zprime-Dilepton/blob/main/processNano/dielectron_eff_processor.py) and [dimuon_eff_processor.py](https://github.com/aman0404/Zprime-Dilepton/blob/main/processNano/dimuon_eff_processor.py) scripts. To run these scripts, the run_nanoProcessing.py file is used with label --eff_mu and --eff_el labels for dimuon and dielectron respectively. The data, bkg and signal samples are listed in this file. One can choose to run over any number of samples and make a selection in this file. To run over a specific year, --year XXXX argument can be passed.

The output parquet files can be used to create histograms with acceptance and efficiency selections (These scripts need to be added). Finally, the acceptance times efficiency can be plotted with the following scripts. 

Plotting scripts for the acceptance times efficiency (muon channel):  [Here](https://github.com/aman0404/Zprime-Dilepton/tree/main/misc_scripts/acc_eff_muon)

Plotting scripts for the acceptance times efficiency (electron channel):  [Here](https://github.com/aman0404/Zprime-Dilepton/tree/main/misc_scripts/acc_eff_elec)

The acceptance times efficiency is plotted in different stages to understand the effect of each selection. The acceptance times efficiency of selecting two muons in a given detector region and with high pT muon ID and trigger can be plotted with [plot_acc_eff.C](https://github.com/aman0404/Zprime-Dilepton/blob/main/misc_scripts/acc_eff_muon/plot_acc_eff.C). Here, the denominator is total number of events and numerator is events passing detector acceptance and muon selection.

Similarly, the acceptance times efficiency of selecting two muons with accepting two jets in a given detector region can be plotted with [plot_jet_acc.C](https://github.com/aman0404/Zprime-Dilepton/blob/main/misc_scripts/acc_eff_muon/plot_jet_acc.C). 

acceptance times efficiency for selecting two muons and vetoing b jets (0b channel): [plot_jet_acc_eff.C](https://github.com/aman0404/Zprime-Dilepton/blob/main/misc_scripts/acc_eff_muon/plot_jet_acc_eff.C).

acceptance times efficiency for selecting two muons and selecting 1 b jet (1b channel): [plot_jet_acc_eff_1b.C](https://github.com/aman0404/Zprime-Dilepton/blob/main/misc_scripts/acc_eff_muon/plot_jet_acc_eff_1b.C)

acceptance times efficiency for selecting two muons and selecting at least two b jets (2b channel): [plot_jet_acc_eff_2b.C](https://github.com/aman0404/Zprime-Dilepton/blob/main/misc_scripts/acc_eff_muon/plot_jet_acc_eff_2b.C)

The scripts for plotting the acceptance times efficiency in electron channel are named in a similar way as muon channel.

Please note that the acceptance times efficiency is plotted for Barrel-Barrel and Barrel-Endcap regions separately. Please modify the scripts to add dedicated input files.
***


### 2. Creating the output histograms

The second step includes reading the output parquet files from the first step, apply event level selections and creating histograms. These histograms are written in `Hist` [format](https://pypi.org/project/hist/) and are stored in `pickle` format. The information stored in these pickle files is bin-by-bin with different weights applied. The scripts that are used to create these histograms can be found in `doAnalysis` [folder](https://github.com/aman0404/Zprime-Dilepton/tree/main/doAnalysis). A brief description of these scripts is mentioned below.

If you are running for dimuon channel (signal region/fake, DY CR), `--flavor` or `-f` can be set to mu
If you are running for dielectron channel (signal region/fake, DY CR), `--flavor` or `-f` can be set to el
If you are running for emu channel (ttbar CR), `--flavor` or `-f` can be set to emu

Note that the DNN selection is applied in all the channels. If you need to turn of the DNN cut, please edit lines in `doAnalysis/categorizer.py` 

To create a muon pt histogram for 2018 data:

`python3 run_analysis.py -y 2018 -l testing_DY_MC_2018 -f mu -sl 36259`

The output pickle file with this histogram detail is stored in `depot` at the predefined path `testing_DY_MC_2018/stage2_histograms/mu1_pt/2018/`.


***
### 3. Plotting the histograms

In the third step, we create the plots (in pdf or png format) and template root files which contains root histograms: `TH1f` or `TH2F`. The second step is performed with the scripts in `produceResults` [folder](https://github.com/aman0404/Zprime-Dilepton/tree/main/produceResults).

A brief description of each of these scripts and their functionality is mentioned below. 

To plot the muon pt for 2018 data:

`python3 run_results.py -y 2018 -l testing_DY_MC_2018 -f mu -sl 38531`

This will save output plots in `plots` folder.

If you need to save the root histograms, switch the boolean `save_templates` to True in `run_results.py`. The output root histograms will be written in files and will get stored in `depot` at the predefined path `testing_DY_MC_2018/stage3_templates/`.

***
 
### Limit calculation

The analysis uses the CMS combine tool to estimate the limits with Bayesian techniques. The limits are estimated
separately for dielectron and dimuon events, each time combining all data-taking years and pseudorapidity categories. The limits are estimated for each b jet final state for sensitivity studies and for combined b jet final states to get the total limit for a particular signal model.

**The detailed description of the limit calculation framework is given [here](https://github.com/aman0404/Zprime-Dilepton/wiki/Limit-calculation).**

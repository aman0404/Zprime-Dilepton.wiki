This framework is used to create shape-based datacards and to estimate the limits for different signal models. **All the scripts can be found [here](https://github.com/aman0404/Zprime-Dilepton/tree/main/limit_calculation).**

To simplify the explanation, let's divide this task in three parts:

1. Creating datacards
2. Estimating the observed and expected limits
3. Plotting the limits 

### Creating datacards

The datacards are created by just reading the signal region output histograms for different backgrounds, signals and data. The functionality to create datacards is pretty straightforward and is described below in detail. 

For this analysis, the events are divided into different b jet final states (0b, 1b, and 2b) and in pseudorapidity regions (BB and BE). These categories are present in dimuon and dielectrons channels. In addition to this, the events are divided in different data-taking years such as 2016pre, 2016post, 2017 and 2018. Therefore, the datacards are created for each of these categories per channel. The datacards are shape-based datacard and the final fit variable is dilepton invariant mass distribution. Therefore, in the last step of the analysis, the dilepton mass distributions for data and all the contributing backgrounds with their systematic uncertainties are stored in per data-taking year, per b jet multiplicity, and per BB/BE region. 

For example, these root files are named as 0b_bb_2018.root and so on. The `https://github.com/aman0404/Zprime-Dilepton/blob/main/limit_calculation/createInputs.py` script reads these root files and create histograms with desired binning and different systematic uncertainties.


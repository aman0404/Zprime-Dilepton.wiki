The lepton flavor ratio is estimated by dividing the particle-level event yields from dielectron and dimuon channels in the bins of dilepton invariant mass. The muon and electrons events cannot be directly compared due to different resolution and acceptance. The bin migration effects due to different mass resolution are quantified as response matrices, which describe the probability that an event generated in a given mass bin migrates to another bin in the reconstructed mass spectrum. The response matrices are then inverted and applied to the reconstructed mass spectra to unfold them to particle level. 

The response matrices are obtained as 2D-histograms of reconstructed versus generated mass using all events which pass the selection, and are normalized so that for each generated mass bin the reconstructed mass bins sum to 1. The response matrices are obtained from the Drell-–Yan MC samples for events passing the full analysis selection, including DNN-based selection in 1b and 2b channels. The 2018, 2017 and 2016 response matrices are obtained for BB and BE regions separately for 0b, >=1b channels for dimuon and dielectron events.

To create the response matrix, say for dimuon BB 2018, the parquet file output from stage 1 is used. In order to run over all parquet files, dask client is used to parallelize this task using `dask dataframes`, instead of `pandas dataframes`. Therefore, it is suggested to create client before running the script to create response matrices. The scripts can be found [here](https://github.com/aman0404/Zprime-Dilepton/tree/main/misc_scripts/response_matrix). The 2D histograms are created using pyROOT. Please note that the scripts are for one data-taking year. Please update the input file path to run for different taking periods. 

During unfolding step, different systematic uncertainties are passed as an alternate response matrices. The alternate response matrices are generated in the same script by using different up/down weights which are saved in parquet files. 


For >=1b region, the DNN based selection is applied on top of signal region selections applied in stage 1. Due to low statistics in 2b region, 1b and 2b region are combined and therefore response matrices for >=1b region are created. Here as well, the network is imported and a selection with DNN score > 0.6 is applied.

*** 
### Instructions to run the scripts

The slurm node can be specified using -sl label. The pseudorapidity region can be specified using -r label.

For example, to create response matrix for dimuon 0b channel (BB region):

`python3 response_matrix.py -sl xxxxx -r bb `




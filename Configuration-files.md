Here a more detailed description of the configuration files is given. The different files are stored in the [config](https://github.com/aman0404/Zprime-Dilepton/tree/main/config) folder. 

* [**cross_section.py**](https://github.com/aman0404/Zprime-Dilepton/blob/main/config/cross_sections.py) lists the cross section of different MC background and signal samples. The name of the samples in this file should be consistent to the sample name in [datasets.py](https://github.com/aman0404/Zprime-Dilepton/blob/main/config/datasets.py) and [run file](https://github.com/aman0404/Zprime-Dilepton/blob/main/run_nanoProcessing.py).

* [datasets.py](https://github.com/aman0404/Zprime-Dilepton/blob/main/config/datasets.py) lists the sample names and paths for data and MC samples for three years.

* [jec_parameters.py](https://github.com/aman0404/Zprime-Dilepton/blob/main/config/jec_parameters.py) lists the name of the Jet energy corrections to be applied. The file consists of Run2 UL information and is taken from the JETMET POG. These files are locally stored in the `data` [folder](https://github.com/aman0404/Zprime-Dilepton/tree/main/data/jec). More information about the recommendations can be found at the [JETMET POG twiki](https://twiki.cern.ch/twiki/bin/viewauth/CMS/JECDataMC#Recommended_for_MC). 

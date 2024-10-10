## General description

The framework is written with COFFEA package and uses NANOAODSCHEMA or `coffea.nanoevents` to read and analyze events. The main analysis code can be `processNano` [folder](https://github.com/aman0404/Zprime-Dilepton/tree/main/processNano). The analysis (selections and output) is defined  `dimuon_processor.py` and `dielectron_processor.py`. The object level selections or variable definitions are defined in `muons.py`, `electrons.py` and `jets.py`. Weights and scale factor handling is defined in `weights.py`. Some mathematical functions such as four vector, deltaR, bbangle etc are defined in `utils.py`. 

A brief description of each of these is mentioned below.


## Output

The output of this initial step is stored in pandas dataframe format and is written in `.parquet` files which can be read with `pandas` or `dask` dataframe.
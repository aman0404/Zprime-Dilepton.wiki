## Welcome to the high mass dilepton search wiki!

In this wiki page you will find all the information needed to install, setup and use the Analyzer framework for your analysis. Also, modifications, new features and instructions on how to use them can be found here.

If you have suggestions or need more information, please contact Amandeep Kaur (amandeep.kaur@cern.ch)

## Framework overview

* Data analysis is performed based on the CMS NanoAOD data format using the [columnar approach](https://indico.cern.ch/event/759388/contributions/3306852/attachments/1816027/2968106/ncsmith-how2019-columnar.pdf), making use of the tools provided by [coffea](https://github.com/CoffeaTeam/coffea) package.

* The analysis workflow is efficiently parallelised using [dask/distributed](https://github.com/dask/distributed) with either a local cluster (uses CPUs on the same node where the job is launched), or a distributed Slurm cluster initialized over multiple computing nodes. The instructions for the Dask client initialization in both modes can be found [here](https://github.com/aman0404/Zprime-Dilepton/blob/main/docs/dask_client.md) and [here](https://analysis-facility.physics.purdue.edu/en/latest/guide-dask.html).

### Prerequisites

Instructions on how to get and set up your computing accounts, and the Analyzer framework that runs over NanoAOD samples can be found in the [Installation page](https://github.com/aman0404/Zprime-Dilepton/wiki/Installation).

## Running the framework

At the moment we run our framework at the Purdue cluster and [Purdue Analysis Facility](https://analysis-facility.physics.purdue.edu/en/latest/). Instructions on how to run the Analyzer framework can be found at the [Job Submission wiki page](https://github.com/aman0404/Zprime-Dilepton/wiki/Running-the-framework).

Some notes that can help you with troubleshooting from previous versions of the framework can be found [here](https://github.com/aman0404/Zprime-Dilepton/wiki/Troubleshooting).

***

## Configuration files
A detailed description of the options in each configuration file can be found in the [Configuration files page](https://github.com/aman0404/Zprime-Dilepton/wiki/Configuration-files).


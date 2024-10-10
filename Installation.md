Installation of the Analyzer Framework

The analysis can be run over any Purdue clusters backed by Purdue CMS Tier-2 operations. Most commonly used clusters are [hammer](https://www.rcac.purdue.edu/compute/hammer) and [geddes](https://www.rcac.purdue.edu/compute/geddes). More details on Purdue CMS Tier-2 operations can be found [here](https://www.physics.purdue.edu/Tier2/user-info/index.php).


### Instructions to login to Purdue CMS front-end on hammer

Purdue CMS front-end (fe00 and fe01) servers use hammer resources. These servers operate in a same way as CERN lxplus. Each user has 25Gb of memory allocation to install, save or run analysis. To login to any of the front-end machines, one should have an access to [Purdue Boiler key Two-Factor authentication](https://www.purdue.edu/apps/account/IAMO/BoilerKeyNew/Purdue_CareerAccount_BoilerKey_FAQ.jsp).

`ssh -XY username@hammer.rcac.purdue.edu`

You will either land on cms-fe00 or cms-fe01, depending on the machine load or the available resources.

To avoid entering password from a secure local machine, one can setup SSH keys to login. The instructions to generate and save SSH keys are available [here](https://www.rcac.purdue.edu/knowledge/hammer/accounts/login/sshkeys).

***

### Setting up conda environment and installing packages

One can build analysis framework in a dedicated folder in the /home/username/ directory. To run the analysis framework, one need to setup the conda environment and install some libraries. Thanks to Purdue CMS computing team, a common analysis software is built which can be used without going through the tedious installation.

The details of the common analysis conda environment and the pre-installed packages can be found [here](https://analysis-facility.physics.purdue.edu/en/latest/doc-software.html). The pre-installed conda environment can be set with the following commands on hammer machines.

`source /etc/profile.d/modules.sh`

`module --force purge`

`module load anaconda/2020.11`

`conda deactivate`

`source activate /depot/cms/conda_envs/kaur214/hmumu_root`

`source /cvmfs/cms.cern.ch/cmsset_default.sh`

`voms-proxy-init --voms cms --valid 192:0:0`


`cvmfs` is set to run cms related commands such as dasgoclient etc. Remember to keep your proxy certificate at one place. For that, you can put the following line in your `.bashrc`. Please keep in mind that any symlinks to paths or pre-installed packages should not be added to `.bashrc` as it may overwrite some default paths and can interfere with the libraries.

`export X509_USER_PROXY=/home/username/x509up_uXXXXXX`
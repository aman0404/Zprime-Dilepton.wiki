The analysis workflow is efficiently parallelised using [dask/distributed](https://github.com/dask/distributed) with either a local cluster (uses CPUs on the same node where the job is launched), or a distributed Slurm cluster initialized over multiple computing nodes. 

### To setup a slurm cluster on hammer

I prefer setting up the cluster and running the analysis in `tmux` or `screen`, so that it keeps on running in batch mode and then you can logout at any time from the session. You do not need this if you are using Analysis Facility.

To setup the slurm cluster, first activate the conda environment with the instructions listed in this [installation page](https://github.com/aman0404/Zprime-Dilepton/wiki/Installation). Now, follow these instruction to start the cluster:

`ipython -i slurm_cluster_prep.py`

`[1] clusterA = SLURMCluster( project='cms', cores=1, memory='8GB',walltime='1-00:00:00', job_extra=['--qos=normal', '-o /tmp/dask_job.%j.%N.out','-e /tmp/dask_job.%j.%N.error'])`

`[2]  clusterA.adapt(minimum=10, maximum=100)`

`[3] clusterA`

Your cluster would look something like this:

`SLURMCluster(f24d5f42, 'tcp://128.211.148.60:xxxxx', workers=10, threads=10, memory=74.50 GiB)`

where `128.211.148.60` is the node_ip and `xxxxx` is the port. Make sure you have this node_ip in your run_*.py scripts. The port can be passed as an argument `-sl` while processing.

Besides this, make sure you close the cluster once the job is finished. You can check the clusters running with `squeue -u username` and can kill the cluster either with `clusterA.close()` or `scancel -u username`. 

More things to keep in mind:

1. Start the cluster from the folder you are running your jobs so that workers can talk back to your directory to read files.
2. If you need to make some changes to the scripts in processNano or doAnalysis folders and launch the jobs again, make sure to kill the existing cluster and start a new cluster as workers keep the files in memory and your changes may not be implemented on new run.

For any issues, feel free to contact Stefan Piperov and Dmitry Kondratyev.
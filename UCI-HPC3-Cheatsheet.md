

#### 1. About HPC3

* HPC3 - High Performance Community Computer Cluster
* CentOS6 -> CentOS7
* SLURM job scheduler
* Module system - environment modules

#### 2. Accounts & Login

* Old HPC user: account automatically transferred. (Inactive accounts deleted after 1 year)
* Acquire a new account: email hpc-support@uci.edu
* `ssh anteater@hpc3.rcic.uci.edu`  or `ssh hpc3.rcic.uci.edu -l anteater`. Use `-X -Y` options to enable x11 graphics forwarding.

#### 3. Account Charging

Personal core hours: 1000 hours of accounted jobs, not refilled. Unlimited free jobs. 

Research group shared hours: 200,000 per fiscal year.

Can purchase more hours / hardware.

##### HPC3 Available Queues

|      Partition      | Default memory/core | Max memory/core | Default / Max runtime | [Cost](https://rcic.uci.edu/hpc3/slurm.html#_how_accounts_are_charged) | Jobs preemption |
| :-----------------: | :-----------------: | :-------------: | :-------------------: | :----------------------------------------------------------: | :-------------: |
| **CPU Partitions1** |                     |                 |                       |                                                              |                 |
|    **standard**     |        3.0GB        |      6.0GB      |     2day / 14day      |                         1 / core-hr                          |       No        |
|      **free**       |        3.0GB        |     18.0GB      |      1day / 3day      |                              0                               |       Yes       |
|      **debug**      |        4.5GB        |     18.0GB      |     15min / 30min     |                          1/core-hr                           |       No        |
|     **highmem**     |        6.0GB        |     10.0GB      |     2day / 14day      |                          1/core-hr                           |       No        |
|     **hugemem**     |       18.0GB        |     18.0GB      |     2day / 14day      |                          1/core-hr                           |       No        |
|     **maxmem**      |     1.5TB/node      |   1.5TB/node    |      1day / 2day      |                          40/node-hr                          |       No        |
| **GPU Partitions2** |                     |                 |                       |                                                              |                 |
|       **gpu**       |         3GB         |       6GB       |     2day / 14day      |                     1/core-hr, 32/GPU-hr                     |       No        |
|    **free-gpu**     |         3GB         |      9.0GB      |      1day / 3day      |                              0                               |       Yes       |
|    **gpu-debug**    |        4.5GB        |      9.0GB      |     15min / 30min     |                     1/core-hr, 32/GPU-hr                     |       No        |

##### Free jobs

Not charged to account.
Allows the cluster to run at 100% utilization. Allocated jobs could kill a running free job anytime. The design for HPC3 makes around 20% of the cluster available for free jobs.

##### Allocated jobs

Charged to account according to:

|                Using                 | Will be charged |
| :----------------------------------: | :-------------: |
|           1 core X 1 hour            |     1 units     |
|          1 core X 6 minutes          |    0.1 units    |
|          10 cores X 1 hour           |    10 units     |
| ( 1 GPU-core + 1 CPU core ) X 1 hour |    33 units     |

##### Some Reminders

* Debug & test using free. Utilize interactive shell / srun.
* **[IMPORTANT] Never run computational jobs on login nodes ( ˘︹˘ )**
* Don't transfer data on login nodes

#### 5. Slurm: Simple Linux Utility for Resource Management

Workload manager for Linux clusters, makes parallel computing easier.

##### Batch job: `sbatch`

Example:

```bash
#!/bin/bash
#SBATCH --job-name=test      ## Name of the job.
#SBATCH -p free          ## partition/queue name
#SBATCH --nodes=1            ## (-N) number of nodes to use
#SBATCH --ntasks=1           ## (-n) number of tasks to launch
#SBATCH --cpus-per-task=8    ## number of cores the job needs
#SBATCH --error=slurm-%J.err ## error log file
#SBATCH --gres=gpu:V100:4    ## number of gpus to use

# Run command hostname and save output to the file out.txt
srun hostname > out.txt
```

##### Immediate Job: `srun`

Compare sbatch and srun:

* Srun is more useful for debug, and often used to create job steps in batch scripts.
* Sbatch is batch processing and non-blocking.

##### Interactive Job:

 Request interactive shell by `srun -p free --pty bash -i`. Add `--x11` option for interactive gui job.

##### Check account balance:` sbank balance statement`

##### Check queue status for jobs: `squeue -u <username>`

##### Cancel a specific job: `scancel <jobid>`. 

#### 6. Environment Modules

> The Environment Modules provides for the dynamic modification of a user's environment ia module files. Modules can be loaded / unloaded dynamically and atomically in a clean fashion. Recommend using module anaconda/2020.07 to control experiment environments.

##### Commands

`module list`: list currently loaded env modules

`module load/unload [module name]`: load/unload desired module

`module avail [keyword]`:  check all available modules with the keyword

`module keyword [keyword]`: search for module names & inside module definition

`module whatis [module name]`:  information on module

`module display [module name]`: more detailed than `whatis`. Includes env viariables' status.

##### User-authored modules

Users can add additional modules for personal / group usage.

##### Limitations

The sequence of loading modules matters! When a module changes an environment variable, it does not record the previous version of that var.


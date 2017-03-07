# Overview

This tutorial aims to provide a 5 minute introduction to RADICAL-Pilot and its ability to execute multiple concurrent simulations on TITAN. Here we use GROMACS -- a commonly used MD kernel as an example. 

# How to set Radical Pilot on ORNL's TITAN

## Setting of Environment Variables
`export LD_PRELOAD=/lib64/librt.so.1`
### MongoDB URL 
`export RADICAL_PILOT_DBURL=mongodb://144.76.72.175/alessio`

**Please note that this database url is available for small tests. Use your own database for large experimental campaigns**


## Module Loading for the creation of the virtualenv
`module load python`

`module load python_setuptools`

`module load python_virtualenv`

`module load python_pip`

## Download from git hub

`git clone https://github.com/radical-cybertools/radical.pilot` **branch:** `devel`

`git clone https://github.com/radical-cybertools/radical.utils` **branch:** `devel`

`git clone https://github.com/radical-cybertools/saga-python` **branch:** `devel`



## Creation of the virtualenv

`virtualenv <name>`


## Activate the virtualenv

`source <name>/bin/activate`

## Installation of all the requirements in the virtualenv (Assuming radical-utils, saga-python and radical-pilot in the same directory)

`pip install radical-utils/ saga-python/ radical-pilot/`


# Run an example (Gromacs simulation)

The example considers a workload composed of single thread gromacs simulations. Gromacs simulations are distributed in pipelines composed of an arbitrary and possibly different number of stages. 
Given a pipeline, a simulation belonging to the stage k cannot start before all the simulations of the stage (k-1) are completed.
The number of cores and the structure of the workload is received as input.
If the user does not set any input, the script runs the pipeline described in ``workload.json`` on 128 cores.

## Download of the example

`git clone https://github.com/ATLAS-Titan/misc/`

`cd misc/fireworks`



## Test if gromacs is accessible 
Try to reach the executable at:

`/lustre/atlas/scratch/aleang9/csc108/gromacs/bin/gmx_mpi`

If the executable is not accessible then change the path at line **5** in CUDef.py

**Note that an Open-MPI version of gromacs must be used. Cray-MPI is not orte compatible. Thus, the module available on TITAN cannot be used**

To compile your own Open-MPI gromacs follow [this link](https://github.com/ATLAS-Titan/misc/wiki/Compile-Gromacs-on-TITAN-with-Open-MPI)
 

## Example

## Workload description - JSON file

The pipeline is specified through a json file that contains a matrix in which the item (i,j) describes the number of Gromacs simulation at the jth stage of the ith pipeline. 
### Json File (Example)
For instance, the following JSON file
```
[
        [2,3,4],
        [4,1]
]
```
***Each Gromacs simulation requires ~25 minutes. Be careful to choose a concurrency degree that allows the workload to terminate its execution in two hours. As rule of thumb, the number of CUs should not be more than four times the number of cores assuming that all the cores are used constantly.***


describes a workload composed of two pipelines. The first pipeline is composed of three stages whereas the second is composed of two stages. The first stage of the first pipeline runs two Gromacs simulation, the second stage runs 3 simulation, and so on...


## Run the example (with the virtualenv active)

python example.py \<workload json file\> <# cores of the pilot>

## To know more about Radical Pilot:

[Documentation](http://radicalpilot.readthedocs.io/en/latest/)









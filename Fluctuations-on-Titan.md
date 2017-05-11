# Atlas workload
The following plots depicts three experimental campaigns that have been computed in three different time intervals.
Note that the data do not include any overhead from RP.
All the instances of AthenaMP execute exactly the same simulation.

## Experiment 1 
 The plot depicts the execution time of AthenaMP for simulation of the same 100 events (~77 minutes). AthenaMP instances have been sent for execution on TITAN by using Radical Pilot with different pilot sizes: 200, 500, 1000 and 2000 nodes. The number of CUs per pilot was equal to the number of nodes controlled by the pilot. 

![Weak scalability ](https://github.com/codar-bnl/md-workflows/blob/master/misc/plots-fluc/weak1Fluc.gif)


## Experiment 2
 The second plot depicts the execution time of AthenaMP for simulation of the same 16 events (~17 minutes). AthenaMP instances have been sent for execution on TITAN by using Radical Pilot with different pilot sizes: 256, 512, 1024 and 2048. The number of CUs per pilot was equal to five time the size of the pilot.

![Weak scalability 2](https://github.com/codar-bnl/md-workflows/blob/master/misc/plots-fluc/weak2Fluc.gif)

## Experiment 3

 The third plot depicts the execution time of AthenaMP for simulation of the same 16 events (~20 minutes). AthenaMP instances have been sent for execution on TITAN by using Radical Pilot with different pilot sizes: 256,512,1024 and 2048. The number of CUs per pilot was always equal to 2048.

![Strong scalability](https://github.com/codar-bnl/md-workflows/blob/master/misc/plots-fluc/strongFluc.gif)

# Molecular dynamics workload
The following plots depicts three different experimental campaigns by using Gromacs to simulate molecular dynamics.  
## Experiment 1 
 The first plot depicts the execution time of Gromacs. Gromacs instances have been sent for execution on TITAN by using Radical Pilot with different pilot sizes: 8,16,32 nodes. The number of CUs per pilot was equal to 128, 256 and 512 respectively. 

![Weak scalability](https://github.com/codar-bnl/md-workflows/blob/master/misc/plots-fluc/weakMD.gif)

## Experiment 2
 The second plot depicts the execution time of Gromacs. Gromacs instances have been sent for execution on TITAN by using Radical Pilot with different pilot sizes: 8,16,32 nodes. The number of CUs per pilot was 512 for all the pilot sizes. 

![Strong scalability](https://github.com/codar-bnl/md-workflows/blob/master/misc/plots-fluc/strongMD.gif)


## Experiment 3
 The third plot depicts the execution time of Gromacs. Gromacs instances have been sent for execution on TITAN by using Radical Pilot with pilots working on 32 nodes. The number of CUs per pilot was 512 for all the pilot sizes. 

![Weak scalability](https://github.com/codar-bnl/md-workflows/blob/master/misc/plots-fluc/MD.gif)

# Sleep
The plot depicts the execution time of "/bin/sleep 5" that have been executed on pilot running on 32 nodes. The overall number of "/bin/sleep" was equal to 2560 (five executions per core). 

![Sleep](https://github.com/codar-bnl/md-workflows/blob/master/misc/plots-fluc/sleepFluc.gif)






# Critical time

The plot depicts the execution time of "/bin/sleep 5" that have been executed on pilot running on 32 nodes. The overall number of "/bin/sleep" was equal to 2560 (five executions per core). 

![Time](https://github.com/codar-bnl/md-workflows/blob/master/misc/more-fluc/DevTimes.gif)


# Preliminary Conclusions:

1. **Size pilot does not matter:** fluctuations having the same magnitude are observed for all pilot sizes.
2. **Intra pilot vs Inter pilot:** Execution times within a pilot are compact whereas Execution time belonging to different pilots are very different among each other.
3. **Pilot submission time:** it might have a role because of system’s status and DB utilization.
4. **Error in measurements** 


# Next steps:

1. Run being sleep with a common OpenMPI (might help to isolate RP problems).
2. Run Atlas workload and Molecular dynamics on RAM disk (to cut off the impact of shared filesystem).
3. Rigorous validation of RP timestamps.


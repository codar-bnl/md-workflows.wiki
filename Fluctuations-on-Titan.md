# Atlas workload
The following plots depicts two experimental campaigns that have been done two weeks from each other.
## Experiment 1 
 The first set of data depicts the execution time of AthenaMP for simulation of the same 100 events (~77 minutes). AthenaMP instances have been sent for execution on TITAN by using Radical Pilot with different pilot sizes: 200,500,1000 and 2000 nodes. The number of CUs per pilot was always equal to the number of nodes controlled by the pilot. 
## Experiment 2
 The second set of data  depicts the execution time of AthenaMP for simulation of the same 16 events (~20 minutes). AthenaMP instances have been sent for execution on TITAN by using Radical Pilot with different pilot sizes: 256,512,1024 and 2048. The number of CUs per pilot was always equal to five time the size of the pilot.
Note that the data do not include any overhead from RP.

# Molecular dynamics workload
The following plots depicts two experimental campaigns that have been done two weeks from each other.
## Experiment 1 
 The first set of data depicts the execution time of Gromacs. Gromacs instances have been sent for execution on TITAN by using Radical Pilot with different pilot sizes: 200,500,1000 and 2000 nodes. The number of CUs per pilot was always equal to the number of nodes controlled by the pilot. 
## Experiment 2
 The second set of data  depicts the execution time of AthenaMP for simulation of the same 16 events (~20 minutes). AthenaMP instances have been sent for execution on TITAN by using Radical Pilot with different pilot sizes: 256,512,1024 and 2048. The number of CUs per pilot was always equal to five time the size of the pilot.
Note that the data do not include any overhead from RP.



# Preliminary Conclusions:

1. **Size pilot does not matter:** fluctuations having the same magnitude are observed for all pilot sizes.
2. **Intra pilot vs Inter pilot:** Execution times within a pilot are compact whereas Execution time belonging to different pilots are very different among each other.
3. **Pilot submission time:** it might have a role because of system’s and DB utilization. 

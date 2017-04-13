# Atlas workload
The following plots depicts two experimental campaigns that have been done two weeks from each other.
Note that the data do not include any overhead from RP.
All the instances of AthenaMP execute exactly the same simulation.

## Experiment 1 
 The first set of data depicts the execution time of AthenaMP for simulation of the same 100 events (~77 minutes). AthenaMP instances have been sent for execution on TITAN by using Radical Pilot with different pilot sizes: 200,500,1000 and 2000 nodes. The number of CUs per pilot was always equal to the number of nodes controlled by the pilot. 

![Weak scalability ](https://github.com/codar-bnl/md-workflows/blob/master/misc/plots-fluc/weak1Fluc.gif)


## Experiment 2
 The second set of data  depicts the execution time of AthenaMP for simulation of the same 16 events (~20 minutes). AthenaMP instances have been sent for execution on TITAN by using Radical Pilot with different pilot sizes: 256,512,1024 and 2048. The number of CUs per pilot was always equal to five time the size of the pilot.

![Weak scalability 2](https://github.com/codar-bnl/md-workflows/blob/master/misc/plots-fluc/weak2Fluc.gif)

## Experiment 3

 The second set of data  depicts the execution time of AthenaMP for simulation of the same 16 events (~20 minutes). AthenaMP instances have been sent for execution on TITAN by using Radical Pilot with different pilot sizes: 256,512,1024 and 2048. The number of CUs per pilot was always equal to five time the size of the pilot.

![Strong scalability](https://github.com/codar-bnl/md-workflows/blob/master/misc/plots-fluc/strongFluc.gif)

# Molecular dynamics workload
The following plots depicts two experimental campaigns that have been done two weeks from each other.
## Experiment 1 
 The first set of data depicts the execution time of Gromacs. Gromacs instances have been sent for execution on TITAN by using Radical Pilot with different pilot sizes: 200,500,1000 and 2000 nodes. The number of CUs per pilot was always equal to the number of nodes controlled by the pilot. 

![Weak scalability](https://github.com/codar-bnl/md-workflows/blob/master/misc/plots-fluc/weakMD.gif)

## Experiment 2
 The second set of data  depicts the execution time of AthenaMP for simulation of the same 16 events (~20 minutes). AthenaMP instances have been sent for execution on TITAN by using Radical Pilot with different pilot sizes: 256,512,1024 and 2048. The number of CUs per pilot was always equal to five time the size of the pilot.
Note that the data do not include any overhead from RP.

![Strong scalability](https://github.com/codar-bnl/md-workflows/blob/master/misc/plots-fluc/strongMD.gif)


## Experiment 3
 The second set of data  depicts the execution time of AthenaMP for simulation of the same 16 events (~20 minutes). AthenaMP instances have been sent for execution on TITAN by using Radical Pilot with different pilot sizes: 256,512,1024 and 2048. The number of CUs per pilot was always equal to five time the size of the pilot.
Note that the data do not include any overhead from RP.

![Weak scalability](https://github.com/codar-bnl/md-workflows/blob/master/misc/plots-fluc/MD.gif)

# Sleep

 The second set of data  depicts the execution time of AthenaMP for simulation of the same 16 events (~20 minutes). AthenaMP instances have been sent for execution on TITAN by using Radical Pilot with different pilot sizes: 256,512,1024 and 2048. The number of CUs per pilot was always equal to five time the size of the pilot.
Note that the data do not include any overhead from RP.

![Sleep](https://github.com/codar-bnl/md-workflows/blob/master/misc/plots-fluc/sleepFluc.gif)

# Preliminary Conclusions:

1. **Size pilot does not matter:** fluctuations having the same magnitude are observed for all pilot sizes.
2. **Intra pilot vs Inter pilot:** Execution times within a pilot are compact whereas Execution time belonging to different pilots are very different among each other.
3. **Pilot submission time:** it might have a role because of system’s and DB utilization. 

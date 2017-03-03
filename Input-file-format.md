Here we tell you how to set up your KMC system in input.txt. Examples are provided in the serial and parallel run folders. Lines which begin with a # are comments. Blank spaces at the beginning and ends of lines are ignored.

| Command | Data type | Description |
| --- | --- | --- |
| Number of species | integer | Number of species in the system |
| Number of reactions | integer | Number of reactions in the system |
| Species names | string | Names of each species, used only in the output file |
| Parameter names | string | Names of each rate constant, typically numbered k1, k2, ... |
| Initial state | integer | Initial populations of each species |
| Reactions | integer | Stoichiometric matrix for the reaction network. Each line is a reaction. |
| Rate constants | double | Rate constants for each elementary step. Propensities are a based on mass action kinetics |
| Final time | double | Number of seconds (KMC time) to simulate |
| Number of trajectories | integer | Number of trajectories to use for averaging. For parallel runs, it will round this up to the nearest multiple of the number of processors. |
| write trajectory data | flag | Include this flag if you want to write output files for each individual trajectory. This will take up a lot of storage and slow down your calculation. Best used for debugging purposes. |
| two time scale | flag | Include this flag to activate two time scale mode. |
| Fast reactions | integer | Each line afterwards consists of pairs of forward and reverse reactions to be labeled as fast |

```
Example input file text

another line
```
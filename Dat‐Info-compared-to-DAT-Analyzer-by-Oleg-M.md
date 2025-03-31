Dat Info was inspired by [DAT Analyzer by Oleg M](https://supreme-snowboarding.eu/miscellaneous.htm), it is important to compare the feature sets of these two tools.

Differences:
* DAT Analyzer does not try to guess checkpoint 2 collisions (CP2 is not included in the header of the file, so positional data + level knowledge is needed)
   * Dat Info uses the position data + knowledge of where the checkpoints are in the level to guess CP2
   * Dat Info can tell if CP2 is missed
* DAT Analyzer has some additional fields: "distance break", "speed break", "average speed", "maximum speed", "length of route till finish"
* Dat Info has information about how far the player was from the bounded planes (start point, CP1, CP2, finish point), as well as how far it was from the nearest starting point

# Visual comparison
An example for Forest Medium 54.35 ([Video](https://www.youtube.com/watch?v=hUP-RKbN9mU)), which is interest interesting because the start line is far away (3.4s after starting):

## Output of [DAT Analyzer by Oleg M](https://supreme-snowboarding.eu/miscellaneous.htm)
```shell
❯ ./Replay.exe "0.54.35 Matt.dat"
Data of race of Matt on 2016/8/23
Track: Forest Medium / Forest Hard / v2
 
Displayed time:                          54.35
Start time:                               3.40
Total time:                              57.75
 
Lag before start:                         3.01
Lag after finish:                         3.02
Recording time:                          63.78
 
Checkpoint 1 time:                       20.24
Checkpoint 2 time:                         n/a
 
Length of the route till finish, m:    2678.16
Average speed, km/h:                    166.95
Maximum speed, km/h:                    270.50
 
Distance breaks before/after finish:       0/0
Speed breaks before/after finish:          0/0
```

## Output of [Dat-Info](https://domsleee.github.io/SS-Dat-Info/)
![image](https://github.com/user-attachments/assets/62bec83f-0ec6-4765-8795-26d4bb30740e)

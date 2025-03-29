# What is it?
Supreme Snowboarding saves replay files in `*.dat` files, for example, `Replay_0.dat`.

This tool analyzes the files and provides info about the splits, it is live here: https://domsleee.github.io/SS-Dat-Info/

# Logic to tell tracks apart

## 1.The data we can extract from the replay dat file

### 1.1 The header
The first few bytes of the dat file has some timings:
```typescript
function getTimingData(hexData: string, endNameAddr: number): TimingDataFromHeader {
  // for FM Matt 54.35
  // 63.78 (total recording time)
  // 6.41  (cross start + start delay)
  // 26.65 (checkpoint 1 total time)
  // 60.76 (total time to finish)
  return {
    totalRecordingTimeMs: 10 * parseLittleEndian16(hexData.slice(8, 12)),
    crossStartPlusStartDelayMs: 10 * parseLittleEndian16(hexData.slice(endNameAddr + 2, endNameAddr + 6)),
    checkpoint1TotalMs: 10 * parseLittleEndian16(hexData.slice(endNameAddr + 10, endNameAddr + 14)),
    totalTimeToFinishMs: 10 * parseLittleEndian16(hexData.slice(endNameAddr + 18, endNameAddr + 22)),
  };
}

```
Notable that the checkpoint 2 crossing time is not recorded in the header.

### 1.2 Position data
It also has the position data for every `0.01`, so for a recording of 60.76 seconds, there are 6076 coordinate blocks.

## 2. The data we can extract from the levels
Using `Level_Data.txt`, for example `Data/Levels/Alpine/Tracks/Easy/Day/Level_Data.txt`, we can extract the following objects
* `Player_Start_Location`: A point where the player starts
* `Start_Point`: A bounded plane that starts the timer (a circle of radius 90)
* `Check_Point_1`: A bounded plane that marks checkpoint 1 (a circle of radius 90)
* `Check_Point_2`: A bounded plane that marks checkpoint 2 (a circle of radius 90)
* `Finish_Point`: A bounded plane that marks the finish line, stopping the timer (a circle of radius 90)

It is notable that the coordinate data of the objects do not match their definitions in `Level_Data.txt` when it is actually rendered, because the game moves the object down to match the ground.

A clear example is Alpine Medium:
```
Check_Point_1 {
  uniform_scale        = 1;
  loc                  = {608.411,-465.376,654.901};
  level_inclusion_mask = -1;
  offset               = {0,0,0};
  quat                 = {0.996218,{0,0.0868903,0}};
  melt_height          = 0;
};
```

Using Cheat Engine, the in game x,y,z coordinates are:
> ["xxx_Point_74", [608.411011, -551.169128, 654.901001]],

Mainly, the y-value changed (`Level_Data.txt` is `-465.376`, real value is `-551.169128`) , the x and z values are minor rounding errors.

The Start_Point has `y` of `-817` and the Finish_Point has `y` of `315`, so a smaller value of `y` means that `Check_Point_1` was moved up to match the ground level.

## Special cases

For the 9 main tracks, the starting position can differentiate them, with the exception of
* Alpine Easy/Medium/Hard
* Forest Medium/Hard

For Alpine Easy/Medium/Hard, we can compare when the coordinate data crosses checkpoint 1, with the reported checkpoint 1 time.

Using [circleTool/](https://domsleee.github.io/SS-Dat-Info/circleTool/) to generate the checkpoint 1 circles:

<img src="https://github.com/user-attachments/assets/eeeb78e2-c50c-4b70-be8c-39624b5fe303" width="800">

The data is accurate to `+- 0.01`, and the checkpoint circles do not intersect, and the player can't travel between them within `0.02`.

The problem we are avoiding is, if the data reports:
* `18.01` for checkpoint 1 time
* the coordinate data crosses AE checkpoint 1 in `18.00`
* the coordinate data crosses AM checkpoint 1 in `18.02`

It would be ambiguous between AE and AM, but the player can not go this fast without cheating [calculation for km/h required].

A second special case is [Oleg M's run of Village Medium v2](https://www.youtube.com/watch?v=kPfqeB5JEh0), which is identical to Village Medium except for an added checkpoint 2. Checking if the coordinate data crosses checkpoint 2 can identify that this is v2 run.

## Logic - Scoring
The scoring is:
1. The player starts within 2 units of any `Player_Start_Location`
2. The first cross of any `Start_Point` is within `+-0.01` of the reported time
3. The first cross of any `Check_Point_1` is within `+-0.01` of the reported time
4. The first cross of any `Finish_Point` is within `+-0.01` of the reported time
5. A cross of any `Check_Point_2` exists with all of these true:
    * After the first cross of any `Start_Point`, if it exists
    * After the first cross of any `Check_Point_1`, if it exists
    * Before the first cross of any `Finish_Point`, if it exists


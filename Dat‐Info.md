Live link: https://domsleee.github.io/SS-Dat-Info/

Gets information from *.dat replay files of [Supreme Snowboarding](https://en.wikipedia.org/wiki/Supreme_Snowboarding).

Based on the awesome [DAT Analyzer by Oleg M](http://lohec.ho.ua/bonus.htm).

Supreme Snowboarding saves replay files in `*.dat` files, for example, `Data\Levels\Alpine\Tracks\Easy\Replays\Replay_0.dat`.

| Valid replay (0.21m from missing Checkpoint 2) | Replay missing Checkpoint 2, mentioned in [this PR](https://github.com/domsleee/SS-Dat-Info/pull/3#issue-2904449939)|
|--------|------|
|![image](https://github.com/user-attachments/assets/ee67a529-4730-497a-a090-3e153332b6a2)|![image](https://github.com/user-attachments/assets/6d32def4-f7cb-4d73-aa4b-ba7fcfd4350e)|

# Usage - CLI

```shell
❯ bun start analyze '..\threejs\public\replays\Village\Hard\0.56.47 Dom.dat'
$ bun src/index.ts analyze "..\\threejs\\public\\replays\\Village\\Hard\\0.56.47 Dom.dat"
{
  playerName: "Dom",
  trackName: "VillageHard",
  displayedMs: 56470,
  startMs: 1970,
  totalMs: 58440,
  lagBeforeStartMs: 3010,
  lagAfterFinishMs: 3020,
  recordingMs: 64470,
  checkpoint1Ms: 14690,
```

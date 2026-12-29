# How to Run Spatial Rift Lab

## Windows download

Download the Windows ZIP and `SHA256SUMS.txt` from the [latest release](https://github.com/aayushmotwani-dev/NeonRiftArena/releases/latest). The Windows player is unsigned. You can also preview the screenshots in the README or open the source in Unity.

In PowerShell, from the download folder, run

```powershell
Get-FileHash .\NeonRiftArena-Windows.zip -Algorithm SHA256
```

Compare the hash with the entry in `SHA256SUMS.txt`. A match checks file integrity. If the values differ or Windows blocks the app, stop and use the Unity source instructions below.

Extract the full ZIP. Keep the data folder and DLLs beside `SpatialRiftLab.exe`. Open the executable only if you trust the source.

## Controls

- `1`, `2`, `3` — select a different simulated room scan
- `Tab` — cycle through room layouts
- `Enter` — deploy after scanning finishes
- `WASD` — move
- Mouse — aim
- Left mouse button — fire
- `Space` — dash with brief invulnerability
- `Escape` — pause/resume
- `R` — restart after victory or defeat

## What to try first

1. Stay on the opening screen and press `1`, `2`, and `3`.
2. Walls, physical-object anchors, no-go volumes and the safe area are regenerated from the layout data each time.
3. Choose the L-shaped layout. The upper-right volume is unavailable.
4. Press Enter. Enemies spawn only inside the solved playable area.
5. The same layout interface could be fed by real scene-mesh data on Quest, PICO or visionOS.

## Run from Unity

1. Open Unity Hub.
2. Click **Add** and select the `NeonRiftArena` project folder.
3. Open it with Unity `6000.5.3f1`.
4. Wait until the progress indicator finishes.
5. In the Project panel open `Assets → NeonRift → Scenes → NeonRiftArena`.
6. Press Play.

## Make a new Windows build

1. Open the project in Unity.
2. Use the top menu **Neon Rift → Build Interview Demo**.
3. Wait for the build to finish.
4. Open the project folder, then `Build → Windows`.
5. Run `SpatialRiftLab.exe`.

## If it does not open

- Extract the ZIP first; do not run the game while it is still inside the ZIP.
- Keep the complete Windows build folder together.
- Update the graphics driver if Unity reports a Direct3D problem.
- On a university/work computer, copy it to a folder where you can write files.
- The game writes its log to `%USERPROFILE%\AppData\LocalLow\Aayush Portfolio\Spatial Rift Lab\Player.log`.

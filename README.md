# TF2 demo fixer

## [▶ Open the demo fixer](https://kindredtf.github.io/tf2-pov-demo-fix/)

Click the link above and drop your demo onto the page. There is nothing to install, and your demo is never uploaded.

Want to use it offline? [⬇ Download the fixer](https://github.com/kindredtf/tf2-pov-demo-fix/releases/latest/download/tf2_demo_fixer.html) and open the file in your browser. Both links always give you the latest version.

It repairs three things:

- **Old demos that no longer load.** Demos from October 2007 to July 2023 fail in today's TF2 with `CreateDecoders failed`. The fixer converts them so they load again. This works for POV and SourceTV demos.
- **Stuttering POV demos.** If your POV demo stutters even when you render it at a fixed frame rate, the fault may be inside the demo file. The fixer evens out the timing. In our first test it removed every stall and sudden jump in the camera's horizontal movement.
- **Recorded console commands.** Demos replay the commands of whoever recorded them, settings included. The fixer can remove them. This is off until you tick it.

It also works out roughly when a demo was recorded, and warns you if Valve has changed the map too much since then.

The stutter repair does not blur your movement or smooth it over. We have recorded four POV demos in TF2 with it so far, so treat it as a strong lead, not a cure for every demo.

There is also [a guide to the stutter repair, with the clips](https://kindredtf.github.io/tf2-pov-demo-fix/guide.html).

## Stutter repair, before and after

The original is on the left and the repaired demo is on the right, both at normal speed.

- [Running and turning](clips/running.mp4)
- [A demo recorded while the player's game was running slowly](clips/slow-game.mp4)
- [First-person arms during a weapon switch](clips/weapon-switch.mp4)

## Does your demo have the stutter problem?

- Your own view stalls and lurches, most visibly when you run in a straight line.
- It still happens when you render with `host_framerate` or HLAE, and a higher frame rate does not help.
- It is a POV demo, recorded with `record` or by TF2's automatic demo recording. For SourceTV demos, see the note near the end.

## Fix your demo

There is nothing to install. The fixer is a web page that runs entirely in your browser. Your demos are never uploaded, and your original demo is never changed.

1. **[Open the fixer](https://kindredtf.github.io/tf2-pov-demo-fix/).** To use it offline, [download it](https://github.com/kindredtf/tf2-pov-demo-fix/releases/latest/download/tf2_demo_fixer.html) and double-click the file.
2. **Tick what you want fixed.** "Make old demos load" and "Fix stutter" are already on, and it is safe to leave them on.
3. **Drop your demos onto the page.** Demos are `.dem` files, usually in `Steam\steamapps\common\Team Fortress 2\tf` or the `demos` folder inside it. You can drop several at once, or a whole folder.
4. **Click Save.** The fixed copy has `_fixed` and the fixer's version added to its name. Move it into your `tf` folder.
5. **Watch it in TF2.** Open the console and type `playdemo` followed by its name, for example:

```
playdemo mydemo_fixed_v1_4
```

The log under each demo says what was wrong and what was fixed. To fix the stutter in only part of a demo, type the start and end ticks under "Fix stutter". Everything after the end tick is cut from the copy.

Only want the stutter repair? The [smaller fixer](https://kindredtf.github.io/tf2-pov-demo-fix/guide.html) does just that, and you can [download it too](https://github.com/kindredtf/tf2-pov-demo-fix/releases/latest/download/pov_demo_fixer.html).

### If something goes wrong

- **Dropping a demo does nothing:** use the "Choose demos" button instead. If that fails too, update your browser.
- **Stutter says "SourceTV":** only POV demos can have their stutter repaired. See the note near the end.
- **Stutter says "Left alone":** the repair would have made that demo worse, so its timing was kept.
- **"The server clock restarts or jumps":** if the match was paused, get the newest version of the fixer, which handles pauses. Otherwise, enter start and end ticks to repair the parts before and after that point separately.
- **"Bad inline model number" in TF2:** Valve has changed the map since the demo was recorded, so you need the old version. The fixer's page explains how to get it.
- **The map is missing:** put its `.bsp` file in `tf\download\maps`.
- **Your settings or models go odd during playback:** tick "Remove recorded commands" and save the demo again.

## How well old demos work

The person who added old demo support fixed 93 demos, recorded from 2007 to 2025, and played them in TF2 on Linux. All 93 loaded and played, and 81 were played to the end. The fixer's "Tested demos" button lists the ones you can download.

We have tried one old demo on Windows, from a custom map in 2015. It now loads and plays, but TF2 crashes a few minutes in. The original crashes at the same point when we force the game to load it, so the fixer did not cause it. We have not found the reason.

If an old demo works or fails for you, please tell us. That is the most useful thing to test now.

## Prefer Python?

[pov_demo_retime.py](pov_demo_retime.py) makes the same stutter repair. It cannot fix old demos that fail to load. It needs Python 3 and NumPy (`py -m pip install numpy`). On Windows you can drag a demo onto it, or run it from a command window:

```
py pov_demo_retime.py mydemo.dem
py pov_demo_retime.py input.dem output.dem 115000 117500
```

The second line repairs only the ticks you choose. Start about 1,000 ticks before the part you want. Add `--raw` to make a trimmed copy with no repair, for a fair before and after.

## Latest update, 31 December 2026

- **Old demos load again.** Demos from October 2007 to July 2023 can be fixed, POV and SourceTV.
- **Recorded commands can be removed.** This does what [PurgeDemoCommands](https://github.com/eisbaer66/PurgeDemoCommands) by Pazer and eisbaer66 does.
- **More information.** Each demo shows its recording date and a log, with a warning if its map has changed.
- **Easier with many demos.** Drop whole folders and save everything at once.
- **Same stutter repair.** On all 16 POV demos we compared, the result was identical to the 30 December version.

These were added by [Thespikedballofdoom](https://github.com/kindredtf/tf2-pov-demo-fix/pull/1).

### Update, 30 December 2026

These are changes to the stutter repair:

- **Nothing to install.** The repair became a web page. Its result matched the Python script's on all 13 POV demos we tried.
- **Respawns on time.** In one demo, the last version showed some respawns one update late.
- **Smoother turning.** Each stored input holds your exact aim, so the script now places your aim by input number. On one demo, the largest sudden change in turning speed fell from 26° to 10° per frame.
- **Smoother first-person arms.** Inputs now land one per tick 97–100% of the time in the four demos we tested. The last version managed as little as 32%.
- **Paused matches.** The server clock stops during a pause while the demo keeps recording. The pause is kept at its full length, and everything before and after it is repaired.
- **Damaged demos.** A corrupt server clock value is ignored. If the clock restarts, the script stops and tells you where, instead of making a broken demo.
- **Missing movement.** It tells you where nothing was recorded, because movement there is only an estimate.
- **Faster.** A 38-minute demo takes about half a second to repair in the browser.

If you repaired a demo with a version from before 30 December, repair the original demo again, not the repaired copy.

## What the stutter repair changed in our test

| 20 seconds at 60 fps, first demo | Original | Repaired |
|---|---|---|
| Stalls | 142 | 0 |
| Sudden forward jumps | 208 | 0 |
| Game time between frames | 1.6–31.7 ms | 16.5–16.7 ms |
| Vertical jolts | 57 | 22 |

Turning measured about the same as before.

Those numbers are from the first version of the script. We tested the newest version on three demos from other players, with no manual changes:

| Original → repaired, at 60 fps | Stalls | Sudden jumps | Freezes in the arm area |
|---|---|---|---|
| Running and fighting, 16 seconds | 79 → 1 | 161 → 0 | 17 → 0 |
| Slow game, 15 seconds | 77 → 0 | 198 → 0 | 60 → 0 |
| Update only every 3–4 ticks, 12 seconds | 12 → 1 | 0 → 0 | 5 → 0 |

Stalls and jumps are horizontal movement only. The remaining vertical jolts are the main thing left to solve. Several line up with what looks like crouching in mid-air, but we have not confirmed that.

## Why POV demos stutter

Our first demo had received the server's updates in steady order, but saved them with uneven tick numbers. Playback then ran two updates at once, followed by a gap. Because the fault is in the file, a higher frame rate cannot remove it.

The script repairs four things:

- **Packet timing.** Each packet's demo tick wobbled by one against the server tick stored inside it. We renumber packets from the server tick.
- **Your position.** It followed the last command the server had acknowledged. When that number repeated, the view stalled; when it skipped one, the view moved twice as far. We place positions back on that command count.
- **Your aim.** The demo stores it twice, as `viewAngles` and `localViewAngles`. Both must be repaired. The second always matched the newest stored input exactly, so we place aim by input number and carry view shake over separately.
- **Your inputs.** They sit between the packets, one per tick. They are numbered without gaps, so we put them back one per tick. If they bunch up, the first-person arms stutter.

## Check that it worked

Do not rely on your eyes alone. HLAE can save the camera position for every frame:

```
mirv_camio export start "C:\path\camera.cam"
mirv_camio export end
```

Compare the distance moved between frames. We counted a stall when a frame moved less than 40% as far as both of its neighbours, and a jump when it moved more than 160% as far as both. Change one thing at a time and record the same ticks each time.

## Recording tips

- **Class configs can change interpolation during a demo.** Ours replaced the values we had set. Print `cl_interp` and `cl_interp_ratio` during the recording, not before it.
- **Fast-forwarding too hard can crash the game.** `demo_timescale 40` worked every time. At 150, TF2 ran out of memory in our one attempt.
- **`demo_gototick` looped in our scripted recordings.** Fast-forwarding from the start was reliable.
- **Stay safe with HLAE.** Always launch with `-insecure`, use it only for demos, and never join a VAC-protected server with it running. Close TF2 completely before you play normally. Work on copies of your demos and back up your `cfg` folder.

## Help test this

We would like results from old demos that now load, and from other POV demos, especially ones from different players and servers. Useful details are the text the fixer shows when it finishes, a before and after clip, and whether other players look smoother too. We have not measured other players' movement yet.

## A side note on SourceTV demos

The fixer can make an old SourceTV demo load, but it does not repair stutter in one. We found a separate cause of jitter there, in one demo: a scripted camera that moves once per tick. It holds still between ticks while the player keeps moving, so the player appears to snap backwards. There are two ways around it.

### Option 1: keep one frame per tick

TF2 runs at about 66.67 ticks per second. If you capture at 60 fps, the frames drift in and out of step with the camera, and every so often the player snaps. If you keep exactly one frame per tick, every frame catches the camera at the same point in its step.

| Same scripted side camera | Large player jumps between frames |
|---|---|
| 60 fps | 12 of 94 |
| 66.67 fps, one frame per tick | 2 of 104 |
| 133.33 fps, every frame kept | 130 of 209 |
| 133.33 fps, every 2nd frame kept | 1–2 of 104 |

We counted a large jump when the player moved 10 pixels or more sideways between frames, measured at 640×360. At 66.67 fps, the last two came down to 0 of 104 when we also smoothed the camera path and filled in its missing positions.

**A multiple of the tick rate is not enough by itself.** You also have to drop the frames in between. In a shorter test at 466.67 fps (7 × the tick rate), the player snapped 40 times in 40 ticks with every frame kept, and 0 times with every 7th frame kept. At 480 fps, which is not a multiple, keeping every 8th frame still left 4 snaps.

- Set `host_framerate 66.666667` before you record. That is the simplest version.
- For a 60 fps video, play those frames at 60 fps. That runs at 90% speed, so slow the audio to match. Converting to 60 fps at full speed means dropping or blending frames, which can bring uneven motion back.
- This hides the camera's steps; it does not add new camera positions. For smooth slow motion, use option 2.

We measured this on a side-on tracking shot. We also recorded chase, low, overhead and landing shots at 66.67 fps, but did not measure those separately. We have not tested whether it helps POV demos.

### Option 2: use an HLAE camera path

An HLAE camera path works out a new position for every frame, so it works at any frame rate. On the same 40 ticks at 480 fps it had 0 snaps, against 40 for the scripted camera, with `cl_interp` at both 0.015 and 0.030.

- Use HLAE 2.189 or newer. In its Custom Loader, choose `AfxHookSource.dll` from the `x64` folder and `tf_win64.exe`.
- Switch to free camera with `spec_autodirector 0; spec_mode 6`, then use `mirv_campath load` and `mirv_campath enabled 1`.
- If a script generates your path, keep decimal positions. Keyframe time is the server tick × 0.015. The server tick is the demo tick plus an offset that differs per demo; `mirv_campath print` shows the current tick and game time so you can work it out.

Everything here was tested in December 2026 on 64-bit TF2 with HLAE 2.194.0: [github.com/advancedfx/advancedfx](https://github.com/advancedfx/advancedfx)

## How it works and credits

- Stutter repair by kindredtf.
- Old demo support, command removal and the new page by [Thespikedballofdoom](https://github.com/Thespikedballofdoom).
- 13 of the tested demos by PinKushin, from the [Tf2DemoSalvage collection](https://archive.org/details/tf2-demo-salvage-demos).
- [HANDOFF.md](HANDOFF.md) explains the code, and what to do if a TF2 update breaks old demos again.

## License

[MIT](LICENSE)

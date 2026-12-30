# AmpForge for Rocksmith 2014

**F9 18 · Windows x64 · Experimental community beta**

AmpForge puts a guitar amp and pedalboard alongside Rocksmith in the same game window. Open the rig with **Shift+F9**, adjust a knob, and return to full gameplay without switching desktop windows. F9 also opens the RS Extended Range menu.

## What works so far

The test build connected to the game renderer, consumed 199 of 199 control events and restored the test DLL after a normal exit. **Live guitar processing is unverified.** On a Scarlett 8i6 at 48 kHz, the input device opened but the bridge recorded zero stream starts, reads and audio packets. Continuous playback and scoring while adjusting the rig still need testing.

## Before installing

- You need your own compatible Windows installation of Rocksmith 2014. The launcher checks for game checksum `00B13D7C` and a working RSXR `1.0.0-beta.6` installation.
- Back up your profile and saves. Use a separate test copy named `Rocksmith_AmpForge_TEST`. A separate game directory may still use your normal saves.
- No game, songs, profiles, commercial plug-ins or amp models are included. The in-game host uses shared WASAPI output at 48 kHz. Some optional features look for assets under `D:\AmpForge`.
- This repository hosts documentation and issue reports. Only use a Windows ZIP attached to a published GitHub prerelease. If none is listed, the download is pending. GitHub's automatic source archives contain documentation only.

## Test a release

1. Confirm F9 opens RSXR in the test copy. Exit the game and standalone AmpForge.
2. Extract the Windows ZIP outside the game folder. Keep the files together. Read the quick-start PDF, then run `Play.cmd`. The launcher temporarily replaces the test copy's `dinput8.dll` and fits the game window to your main display.
3. Choose the instrument input used by the game. Avoid loopback. Leave the console open. For display-only testing, use `Original-Audio.cmd`.
4. Start a song and press **Shift+F9**. Check the F9 18 footer. Keep levels low and leave POWER off until packets increase and the input meter responds. AmpForge adds a processed return alongside the game's guitar tone.
5. Try the Bass knob and one pedal. Check for pauses, missed notes, double monitoring and clicks. **Mute** silences the AmpForge return. **Full Game** hides the controls. External dialogs can take focus.
6. Exit normally and wait for DLL restoration. After an interruption, close both programs and run `Restore.cmd` from the same kit. To revert the fitted window size, restore the test folder's BeforeSplit INI backup.

## Help test

Open an issue with your input device, channel, packet count, tuner response and whether the song continued during a knob drag. Remove private paths and identifiers. Do not upload game assets or songs.

Independent community project. Rocksmith is a trademark of Ubisoft. No affiliation or endorsement is implied. Third-party notices accompany the Windows package.

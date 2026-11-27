# StereoApp V1.0

StereoApp is a Windows audio mixer with per-app stereo balance. If you're in two calls at once, you can put Zoom on the left and Teams on the right using the same stereo headset.

## Why StereoApp exists

When Zoom and Teams are both playing through the same headset, it can be hard to tell which call someone is speaking on. With StereoApp, you can give each call its own side and set a comfortable volume for each one.

## What it can do

- Adjust volume and left/right balance for each app.
- Snap the balance to center or send an app to one side with **L** or **R**.
- Choose an output device for each app.
- Change the default microphone and speakers in **Master I/O**.
- Run in the tray, start with Windows, and remember window size and text zoom.

## How to run it

[Download StereoApp.exe](https://github.com/febriandaputra13/stereoapp/raw/refs/heads/main/StereoApp.exe) and double-click it to run. It works as a single file on Windows 10 or 11, with no installer or companion files. Use stereo headphones or speakers for left and right balance.

Start playing audio in an app to see it in the mixer. The first slider controls volume. The second adjusts stereo balance and snaps to center. Click **L** or **R** to send the app to one side, or click **↔** to center it.

## Example: Zoom on the left, Teams on the right

1. Connect your stereo headset and select it as the output for both calls.
2. Join the calls or use each app's speaker test so it appears in StereoApp.
3. Click **L** on the Zoom row and **R** on the Teams row.
4. Adjust each app's volume separately. Move the balance slider for a softer split, or click **↔** to center an app.

## Choosing audio devices

- Use an app's output menu to choose a playback device. **Windows default** clears that app's output preference.
- Open **Master I/O** to choose the default microphone and speakers. **Save** reapplies both selections. Apps with their own output preference keep it.
- The **System sounds** output menu changes the Windows default playback device.

Windows mixer changes and saves in Master I/O center the crossfaders. Exiting StereoApp centers the Windows audio sessions. If you minimize the window or hide it in the tray, your current balance stays in place.

## Closing the window and starting with Windows

Open **Settings** to choose whether the close button exits StereoApp, minimizes it to the taskbar, or hides it in the tray. Use the tray icon or run the EXE again to bring the existing window back.

**Start hidden** opens StereoApp in the tray. **Run when Windows starts** launches it hidden when you sign in. Turn off that option before moving or deleting the EXE. StereoApp also remembers the window size and text zoom. Hold **Ctrl** and scroll over the mixer to change the text size.

## Settings and privacy

StereoApp stores window preferences and saved balances in `%LOCALAPPDATA%\StereoApp`. Diagnostic errors may appear in `%LOCALAPPDATA%\SoundStage\errors.log`. Settings and logs stay on your PC. StereoApp does not record audio or send telemetry.

See [SECURITY.md](SECURITY.md) for what the app accesses and how to report a security problem.

## Troubleshooting

- **An app is missing.** Start playback or run the app's speaker test so Windows opens an audio session.
- **The output did not switch.** Check the app's own audio settings. An app that selects its own device may need to use its default setting or reopen playback after a switch.
- **The balance controls are unavailable.** Check that the app is playing through a stereo session. The balance slider works by lowering the opposite channel.
- **The window disappeared.** Check the system tray. If you selected **Hide to the system tray**, closing the window keeps StereoApp running there.

## Build from source

Run these commands in PowerShell from the repository folder. The build uses the Windows .NET Framework C# compiler and writes `StereoApp.exe` to the repository root.

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\build.ps1
```

Run the audio checks with an active stereo output. They use a silent test session.

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\tests\run-tests.ps1
```


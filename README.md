# StereoApp V1.0

StereoApp is a Windows audio mixer with per-app stereo balance. If you're in two calls at once, you can put Zoom on the left and Teams on the right using the same stereo headset.

## Getting started

[Download StereoApp.exe](https://github.com/febriandaputra13/stereoapp/raw/refs/heads/main/StereoApp.exe) and double-click it to run. It works as a single file on Windows 10 or 11, with no installer or companion files. Use stereo headphones or speakers for left and right balance.

Start playing audio in an app to see it in the mixer. The first slider controls volume. The second adjusts stereo balance and snaps to center. Click **L** or **R** to send the app to one side, or click **↔** to center it.

## Devices and settings

- Use an app's output menu to choose a playback device. **Windows default** clears that app's output preference.
- Open **Master I/O** to choose the default microphone and speakers. **Save** reapplies both selections. Apps with their own output preference keep it.
- The **System sounds** output menu changes the Windows default playback device.
- **Settings** includes startup and close options. Hold **Ctrl** and scroll over the mixer to change text size.

Windows mixer changes and saves in Master I/O center the crossfaders. Exiting StereoApp centers the Windows audio sessions. If you minimize the window or hide it in the tray, your current balance stays in place.

Stereo balance lowers the opposite channel. Stereo sessions are required. Apps that select their own devices may need to use their default setting or reopen playback after you change the output.

## Build from source

Run these commands in PowerShell from the repository folder. The build uses the Windows .NET Framework C# compiler and writes `StereoApp.exe` to the repository root.

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\build.ps1
```

Run the audio checks with an active stereo output. They use a silent test session.

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\tests\run-tests.ps1
```


# Security

## Reporting a problem

If **Report a vulnerability** is available under the repository's **Security** tab, use it to send the details privately. Otherwise, open an issue asking for a private contact method. Keep technical details about the vulnerability out of the public issue.

Include the StereoApp version, Windows version, and the steps that triggered the issue. Remove account names, device identifiers, file paths, and other personal information before sharing screenshots or logs.

## What StereoApp accesses

- StereoApp uses Windows audio APIs to list playback devices and sessions, adjust volume and stereo balance, and change routing preferences. It does not record audio or send telemetry.
- Window settings and saved balances stay in `%LOCALAPPDATA%\StereoApp`. Legacy settings and diagnostic logs may be under `%LOCALAPPDATA%\SoundStage`. Logs can contain device names and error details. Check them before sharing.
- **Run when Windows starts** is off by default. If you enable it, StereoApp adds a startup entry for your Windows account. Turn it off before moving or deleting the executable.

## Downloading StereoApp

Download the executable from the link in the repository README. The V1.0 executable is unsigned, so Windows may show an unrecognized publisher warning. You can also build it locally using the instructions in the README.

The V1.0 source, configuration handling, and release files were reviewed. StereoApp has had no independent security audit.

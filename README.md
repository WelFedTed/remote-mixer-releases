# Remote Mixer

Control the Windows audio mixer from your phone: one fader per app (Spotify, Discord, games),
with mute, solo, and master volume. Browser tabs (Chrome, Edge, Firefox) and the people in a
Discord voice chat get their own faders too.

This repository has the **downloads** only. Get the latest version from
[Releases](https://github.com/WelFedTed/remote-mixer-releases/releases/latest):

- `remote-mixer-setup.exe` — the installer for Windows: adds Remote Mixer to the Start menu and to Installed apps (no admin prompt).
- `remote-mixer.exe` — the same app as a portable exe (runs in the system tray, no install). Both update themselves.
- `remote-mixer-extension.zip` — browser extension for Chrome, Edge, Brave (load unpacked in developer mode).
- `remote-mixer-firefox.xpi` — browser extension for Firefox and its forks.

The `ad/` folder is the banner page that the app shows in an isolated frame.

## Privacy

- **Crash reports** are off until you turn them on (the mixer page asks one time; change it in the tray
  menu, **Send crash reports**, or tap **Connected** in the mixer, then **Crash reports**).
  When they are on and Remote Mixer crashes, it sends a short report to `crashes.bashfulbuck.dev`
  the next time it starts. A report has: the versions of Remote Mixer and Windows, the processor type,
  the graphics card and its driver version, the type of error and the place in the code, how long the
  app ran, and fixed words for what it was doing. It has no names, no files or folders, no app or tab
  titles, no IP, web or email addresses, no pairing code, and no ID of you, your PC or your phone.
  When you turn crash reports off, the reports that wait are deleted.
- **Updates**: the app asks GitHub for the latest release (no login, no personal data).
- The mixer works on your network (or your Tailscale network). There are no accounts.

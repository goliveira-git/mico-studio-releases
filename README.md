<p align="center">
  <img src="docs/robot.png" alt="Mico Studio" width="100%">
</p>

<p align="center">
  <a href="https://github.com/goliveira-git/mico-studio-releases/releases/latest"><b>Download the latest version</b></a>
  &nbsp;&nbsp;|&nbsp;&nbsp; Windows 10 and 11 &nbsp;&nbsp;|&nbsp;&nbsp; Free
</p>

Mico Studio is the desktop studio for **Mico**, a small golden-lion-tamarin robot. Use it to see Mico in 3D, design and
drive its round-screen eyes, watch what its body feels, and read its logs, all in one window.

## See Mico

The Robot tab shows Mico in 3D. Its head and wheels move with the live data, and its eyes are the real eye drawings.
Orbit around with the mouse.

## Design the eyes

<img src="docs/moods.png" alt="Eye moods" width="100%">

- Pick a mood, drag to make Mico look around, blink, wink, and change the pupil size.
- With no robot plugged in, the studio draws the eyes itself, exactly as the eye screens would, so you can design moods before the hardware arrives.
- Plug the eyes board in over USB and the same buttons drive the real screens. The serial console shows every reply.

## Watch what Mico feels

<img src="docs/telemetry.png" alt="Telemetry" width="100%">

- Live charts of the battery, the power rails, the wheels, the head servos and the tilt sensor.
- Bumps, pushes and stalls are marked on a timeline.

## Read the logs

Open any of Mico's run logs, follow them live, and filter by level, kind or source.

## Install

1. Download `Mico-Studio-Setup-<version>.exe` from the [latest release](https://github.com/goliveira-git/mico-studio-releases/releases/latest) and run it. It installs for your user only.
2. The installer isn't code-signed yet, so Windows SmartScreen may warn about an unrecognised app. Choose **More info → Run anyway**.

Mico Studio updates itself. It checks when it starts, and a gold button in the header tells you when a new version is
out. You can also check under **Settings → Check for Updates…**.

## Problems and ideas

[Open an issue](https://github.com/goliveira-git/mico-studio-releases/issues/new).

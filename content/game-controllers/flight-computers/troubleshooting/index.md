---
title: Troubleshooting
aliases:
  - /joysticks/winwing/winwing-cdu/troubleshooting/
  - /game-controllers/winwing/winwing-cdu/troubleshooting/
  - /game-controllers/winctrl/winctrl-cdu/troubleshooting/
weight: 80
---

## I do not want MobiFlight to take over the flight computer

To prevent MobiFlight from taking over the flight computer, disable it by following the [disabling game controllers](/game-controllers/disabling/) guide.

## Buttons and LEDs do not work

Button and LED support is not automatic. For each plane, a MobiFlight profile needs to be loaded. Use a [pre-made profile](/guides/using-community-profiles/), or [create a custom profile](/guides/finding-creating-profiles/).

## The font on the display is misaligned or display borders are wrong

MobiFlight relies on the flight computer default power-on display settings for WinCtrl devices. If SimAppPro is run before MobiFlight, the display settings are modified and will result in misaligned content. To resolve the issue, close SimAppPro, then disconnect and reconnect the flight computer from USB to reset the display settings to defaults.

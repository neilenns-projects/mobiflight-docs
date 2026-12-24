---
title: Flight computers
description: Instructions on how to use flight computers with MobiFlight.
next: /game-controllers/flight-computers/detailed-aircraft-information/
aliases:
  - /joysticks/winwing/winwing-cdu/
  - /game-controllers/winwing/winwing-cdu/
  - /game-controllers/winctrl/winctrl-cdu/
weight: 45
---

<!-- markdownlint doesn't know about ### being used inside cards, so disable the rule -->
<!-- markdownlint-disable-file MD001 -->

> [!WARNING]
> MobiFlight and the manufacturer's app (such as SimAppPro) cannot be used with a flight computer at the same time. If using MobiFlight with the flight computer, the manufacturer's app must be completely exited.

MobiFlight supports WinCtrl CDU and Moza MA3F/MB7F flight computer devices. All buttons are automatically available as [game controller inputs](/game-controllers/configuring-input/); however, using the display for output requires additional configuration specific to each aircraft. This page covers the setup process and lists all supported aircraft and their configurations.

## Supported aircraft

All aircraft support all cockpit positions (captain, first officer, and observer as appropriate) unless otherwise indicated.

{{< winctrl-cdu-aircraft-table >}}

## Setup instructions

To use MobiFlight with a flight computer, take the following steps:

{{% steps %}}

### Install the latest version of MobiFlight

MobiFlight version 11 or later is required for flight computer display support.

### Configure the aircraft

Some aircraft, such as the PMDG 737 and PMDG 777, require additional configuration. See the [detailed aircraft information](/game-controllers/flight-computers/detailed-aircraft-information/) for your aircraft.

### Verify the flight computer is detected

Run MobiFlight, then check the display. If MobiFlight detects the flight computer on startup, the display will show **-->MobiFlight<--**.

{{< screenshot image="cdu-display.png" title="Photo of a WinCtrl CDU with -->MobiFlight<-- showing on the display." >}}

{{% /steps %}}

## Tips

- Do not run the manufacturer's app for the flight computer (for example SimAppPro) at the same time as MobiFlight.
- For WinCtrl devices, MobiFlight relies on the flight computer default power-on display settings. If SimAppPro is run before MobiFlight, the display settings are modified and will result in misaligned content. To resolve the issue, close MobiFlight and power-cycle the flight computer before launching MobiFlight again.
- If multiple WinCtrl flight computers are connected, they need to be assigned separate modes. Use SimAppPro to set each flight computer to **CAPTAIN**, **OBSERVER**, or **CO-PILOT** mode.
- Only **default font** is supported.

# A330 Expansion Add-on for GeoFS (samu12pp)

[Leer en español](README_ES.md)

The add-on for the **samu12pp A330-200** in **GeoFS 4.0**: A330 PFD, ND,
ECAM, MCDU and DCDU, systems, sounds, lights and much more. It only works with
that aircraft: with any other one it does nothing.

## What you need

- A computer with **Chrome**, **Edge** or **Firefox**.
- **GeoFS 4.0**: https://beta.geo-fs.com/geofs.php
- The **A330-200 (samu12pp)** from the GeoFS aircraft list (PW or GE
  engines: they fly the same).
- **Tampermonkey**, a free browser extension: https://www.tampermonkey.net

## Install (one click)

1. Install Tampermonkey in the browser.
2. Click the **Install** link of the version you want (table below).
   Tampermonkey opens a page with an **Install** button: press it.
3. Open or reload GeoFS and pick the A330-200.

| Version | Expert | Standard |
|---|---|---|
| Normal | [Install](https://raw.githubusercontent.com/Samu12pp/GeoFS-A330-Expansion-Addon/main/A330_Expert.user.js) | [Install](https://raw.githubusercontent.com/Samu12pp/GeoFS-A330-Expansion-Addon/main/A330_Standard.user.js) |
| MEDIUM (about half the work) | [Install](https://raw.githubusercontent.com/Samu12pp/GeoFS-A330-Expansion-Addon/main/A330_Expert_MEDIUM.user.js) | [Install](https://raw.githubusercontent.com/Samu12pp/GeoFS-A330-Expansion-Addon/main/A330_Standard_MEDIUM.user.js) |
| LIGHT (low-end computers) | [Install](https://raw.githubusercontent.com/Samu12pp/GeoFS-A330-Expansion-Addon/main/A330_Expert_LIGHT.user.js) | [Install](https://raw.githubusercontent.com/Samu12pp/GeoFS-A330-Expansion-Addon/main/A330_Standard_LIGHT.user.js) |

Optional: the **tablet** (take-off and landing performance, map and aircraft
diagram): [Install](https://raw.githubusercontent.com/Samu12pp/GeoFS-A330-Expansion-Addon/main/A330_Tablet.user.js)

Only **one** add-on version at a time. If you install another one, switch the
previous one off in the Tampermonkey dashboard.

If the link only shows a lot of text, Tampermonkey is not installed or is
switched off.

Updates arrive by themselves: Tampermonkey checks for new versions.

## Expert or Standard

- **Expert**: everything, like the real aircraft. The systems depend on the
  switches (real cold & dark start), own autopilot, automatic landing, Auto
  Approach, autobrake, wind and terrain layers on the ND, FUEL REQUEST,
  ARRIVAL page, fuel jettison, and ATC clearances applied with WILCO.
- **Standard**: simpler, to get started. It works even with the switches
  off, uses the GeoFS autopilot and you fly the landing yourself, with the
  approach path on the ND.

**Both include:** A330 PFD, ND, ECAM, MCDU and DCDU, V1/VR/V2 and take-off
runway, GeoFS ATC in the DCDU, weather radar, TCAS with voice orders,
warnings (WINDSHEAR, SPEED SPEED SPEED, runway remaining), GE and PW sounds
inside and outside, and the lights.

**Performance:** each edition comes in three versions. **Normal** for normal
computers, **MEDIUM** if it runs a bit slow (about half the work, slower
screens) and **LIGHT** for low-end computers (screens every 3 s, fixed blinds
and the GeoFS PFD).

## Guides (PDF)

| Guide | English | Spanish |
|---|---|---|
| Cold & dark start (includes how to install) | [PDF](guides/A330_Cold_and_dark_start_guide.pdf) | [PDF](guides/Guia_A330_arranque_cold_and_dark.pdf) |
| Complete beginners guide | [PDF](guides/A330_Complete_beginners_guide.pdf) | [PDF](guides/Guia_A330_completa_para_empezar.pdf) |
| Pilot guide, step by step | [PDF](guides/A330_Pilot_guide_step_by_step.pdf) | [PDF](guides/Guia_A330_piloto_paso_a_paso.pdf) |

In the guides, anything marked (Expert) is only in the Expert.

## Problems

| Problem | What to do |
|---|---|
| The screens show nothing | Check that the Tampermonkey icon shows a small number on the GeoFS page. If not, switch the add-on on in Tampermonkey and reload the page. |
| It runs slowly | Use the MEDIUM or LIGHT version. |
| Two versions installed | Leave only one switched on in Tampermonkey. |

## Credits

- Aircraft, add-on and guides: **samu12pp**.
- Cockpit switch sounds: FlyingCarpet (with permission).
- CPDLC message tone: based on the iniBuilds A340 trailer (with permission).

## License

(c) 2026 samu12pp. All rights reserved. The scripts are free to install and
use in GeoFS, but the code may not be copied, modified, redistributed or
reused. See [LICENSE.md](LICENSE.md).

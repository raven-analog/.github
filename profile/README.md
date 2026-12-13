<p align="center">
  <img src="https://raw.githubusercontent.com/raven-analog/raven/main/docs/readme/hero.webp" alt="Raven Analog G3: analog FPV inside your DJI Goggles 3" width="100%">
</p>

<p align="center">
  <a href="https://github.com/raven-analog/raven"><img src="https://img.shields.io/badge/Raven-receiver-ed0101?style=for-the-badge" alt="Raven, the receiver"></a>
  <a href="https://github.com/raven-analog/raven-webflasher"><img src="https://img.shields.io/badge/Install-web_flasher-13181e?style=for-the-badge" alt="Install with the web flasher"></a>
  <a href="https://github.com/raven-analog/raven/releases/latest"><img src="https://img.shields.io/github/v/release/raven-analog/raven?style=for-the-badge&label=Latest&color=13181e" alt="Latest release"></a>
  <a href="https://discord.gg/dETRDc6Jw2"><img src="https://img.shields.io/badge/Discord-join-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Join the Raven Discord"></a>
</p>

<p align="center">
  <b>5.8 GHz analog on the receiver already in your DJI Goggles 3.</b><br>
  Open <b>ANALOG</b> in <i>Select Aircraft</i>, press <b>5D</b> for the menu. That's it.
</p>

<br>

## ✦ The projects

| | |
| :--- | :--- |
| **[raven](https://github.com/raven-analog/raven)** | The receiver: **QuadFusion** combines all four antennas coherently on the radio chip, the goggles decode the picture in fixed-point NEON and put it straight on the video layer. Plus the RAVEN menu, band scan and channel grid, and the small runtime that installs it. |
| **[raven-webflasher](https://github.com/raven-analog/raven-webflasher)** | The website and installer: plug in the goggles, open it in Chrome or Edge, and **Try in RAM** or **Install**. It turns on ADB, checks the firmware and other mods, and removes Raven again with one click. |

## ✦ On the goggles

| Quick menu | Band scan |
| :---: | :---: |
| <img src="https://raw.githubusercontent.com/raven-analog/raven/main/docs/readme/menu.webp" alt="Quick menu"> | <img src="https://raw.githubusercontent.com/raven-analog/raven/main/docs/readme/scan.webp" alt="Scan result with spectrum"> |

<p align="center">
  <img src="https://raw.githubusercontent.com/raven-analog/raven/main/docs/readme/pipeline.png" alt="Raven pipeline: four antennas, QuadFusion on the Sparrow2, CVBS decode on the goggles, VIDEO0 and the OLED" width="720">
</p>

## ✦ Get started

1. Plug the goggles into a computer with a USB-C cable and power them on.
2. Open the **[web flasher](https://github.com/raven-analog/raven-webflasher)** in Chrome or Edge and connect.
3. **Try in RAM** (gone after a reboot) or **Install** (starts at every power-on).

- **Supported for now:** fully stock DJI Goggles 3 on firmware **01.00.1600**. tinkerglass support comes later.
- **Don't upgrade or downgrade the DJI firmware** while Raven is installed.
- **Remove:** web flasher → connect → **Remove RAVEN**, then restart the goggles once.
- **Questions, help or flight reports:** join the **[Raven Discord](https://discord.gg/dETRDc6Jw2)**.

<br>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/raven-analog/raven/main/docs/readme/logo-dark.png">
    <img src="https://raw.githubusercontent.com/raven-analog/raven/main/docs/readme/logo-light.png" alt="Raven" width="180">
  </picture><br>
  <sub>AGPL-3.0-or-later · runtime derived from <a href="https://github.com/tinkerglass-org/tinkerglass">tinkerglass</a> · not affiliated with DJI · background photo by michasager on Pixabay, free for use under the Pixabay Content License</sub>
</p>

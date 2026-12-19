<p align="center">
  <img alt="Lux High Precision Audio" src="images/banner.png">
</p>

Lux High Precision Audio brings the music of Lyrion Music Server or Roon to your DACs, with the conversion and the
correction you choose for each player.

### [Download, install and user guide → luxhpa.github.io](https://luxhpa.github.io)

<p align="center">
  <img alt="Signal path: the music server, LMS or Roon, feeds LuxDSP, which runs sox_ng2 on the CPU or on a GPU with Vulkan and sends the stream to LuxPlayer and LuxDroid, each playing on its DAC" src="images/signal-path.png">
</p>

## Repositories

| Repository | Content |
|---|---|
| [luxdsp](https://github.com/LuxHPA/luxdsp) | The server: DSP engine, HTTP API, web interface, LMS plugin |
| [luxplayer](https://github.com/LuxHPA/luxplayer) | The player for Linux, macOS, FreeBSD and Windows |
| [luxdroid](https://github.com/LuxHPA/luxdroid) | The Android app: player and remote control |
| [luxprotocol](https://github.com/LuxHPA/luxprotocol) | The protocol between LuxDSP and the players: specification and .NET library |
| [luxoutput](https://github.com/LuxHPA/luxoutput) | The native audio output: Rust library with a C interface and a .NET binding |
| [luxapi](https://github.com/LuxHPA/luxapi) | The types of the LuxDSP HTTP API |
| [luxslimproto](https://github.com/LuxHPA/luxslimproto) | The SlimProto codec |
| [luxroonbroker](https://github.com/LuxHPA/luxroonbroker) | The client of the internal protocol of the Roon Core |
| [luxdesign](https://github.com/LuxHPA/luxdesign) | The design system: tokens, fonts, icons and the brand mark |

## License

Every repository is free software under the GNU General Public License, version 3 or later
(GPL-3.0-or-later).

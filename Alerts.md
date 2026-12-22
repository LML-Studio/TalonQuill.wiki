# Hear a new arrival

[Field guide](https://github.com/LML-Studio/TalonQuill/wiki/Home) / Alerts

[![Simulated sound controls in Auto mode](https://raw.githubusercontent.com/LML-Studio/TalonQuill/7c8f58250d3697431e11717cd5cfc116a8af00a3/docs/images/05-Alerts-Simulation.png)](https://raw.githubusercontent.com/LML-Studio/TalonQuill/7c8f58250d3697431e11717cd5cfc116a8af00a3/docs/images/05-Alerts-Simulation.png)

The first personal badge or confirmed raid marker on a spawn can trigger an alert. If a badge already announced that creature, a later shared marker stays quiet. A group arriving together can share one alert.

| Mode | Behavior |
| --- | --- |
| Normal | One chime |
| Loud | Three calls, plus a taskbar flash where supported |
| Auto | One chime in focus, three calls away, two calls when focus is unknown |

Open `/talonquill alerts`, choose a mode and use **Test in 5s**. Switch windows before the countdown ends. If you need background playback, check WoW's **Sound in Background** option. The addon leaves your volume unchanged.

Right-click **Alerts** to mute or use **Mute** in combat. If **Auto** misses the first away alert, use **Loud** for a consistent plan. [Known first-transition issue](https://github.com/LML-Studio/TalonQuill/issues/2). Native focus reporting varies by client capability and still needs verification.

Next · [Understand the loot report](https://github.com/LML-Studio/TalonQuill/wiki/Loot-report)

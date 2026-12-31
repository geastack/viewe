# VIEWE DesKnob (ESP32-S31)

2.1 inch round LCD (360 × 360, GC9B72 QSPI) · 16 MB flash · [Board definition](https://github.com/geastack/targets/blob/main/targets/esp32-s31/viewe/desknob.json)

The circular 360 × 360 screen clips content at the corners. The clock keeps the hands and time within the visible circle. If the knob powers on but no serial port appears, flip the USB-C plug at the knob. One orientation connects the flashing interface and the other connects the high-speed device port.

## Start with [Analog Clock](https://github.com/geastack/examples/tree/main/apps/analog-clock)

Use Node.js 24 LTS, npm, Git and a USB data cable. Run these commands in the directory where you want the new project.

```sh
npm i -g @geastack/cli
gea create analog-clock --example analog-clock --yes
cd analog-clock
gea setup
```

Choose **Known supported board**, then **VIEWE DesKnob (ESP32-S31)**. Accept `viewe-desknob` as the alias and identify the connected board by its USB serial number. Install ESP-IDF 6.1.1 when the setup wizard offers it. If you already registered the board, skip setup.

Check that the saved target is `esp32-s31-viewe-desknob`. Flashing replaces the installed firmware, so save any firmware you need before continuing.

```sh
gea boards show viewe-desknob
gea flash --board viewe-desknob --app analog-clock
```

The hands start at 10:10 and advance with the running app. The example uses elapsed time, so it does not need Wi-Fi or a real-time clock.

## More projects

- [Temperature Dial](https://github.com/geastack/examples/tree/main/apps/temperature-dial) — Turn the encoder and watch the selected temperature and the illuminated ticks change.
- [Stopwatch](https://github.com/geastack/examples/tree/main/apps/stopwatch-jsx) — Time a run and record laps.
- [Diagnostics](https://github.com/geastack/examples/tree/main/apps/diagnostics) — Open the hardware menu and select a peripheral to inspect its readings.

Browse [GeaStack Examples](https://github.com/geastack/examples/tree/main/apps) and [GeaStack Demos](https://github.com/geastack/demos#readme).

[All VIEWE boards](../)

# VIEWE UEDX80480050E-WB-B (ESP32-S3)

5 inch RGB LCD (800 × 480) · 16 MB flash · [Board definition](https://github.com/geastack/targets/blob/main/targets/esp32-s3/viewe/uedx80480050e-wb-b.json)

Match the **WB-B** suffix on the back of the module. This 800 × 480 model uses an ESP32-S3 and a parallel RGB panel.

## Start with [Sky Hop](https://github.com/geastack/examples/tree/main/apps/sky-hop)

Use Node.js 24 LTS, npm, Git and a USB data cable. Run these commands in the directory where you want the new project.

```sh
npm i -g @geastack/cli
gea create sky-hop --example sky-hop --yes
cd sky-hop
gea setup
```

Choose **Known supported board**, then **VIEWE UEDX80480050E-WB-B (ESP32-S3)**. Accept `viewe-5` as the alias and identify the connected board by its USB serial number. Install ESP-IDF 6.1.1 when the setup wizard offers it. If you already registered the board, skip setup.

Check that the saved target is `esp32-s3-viewe-uedx80480050e-wb-b`. Flashing replaces the installed firmware, so save any firmware you need before continuing.

```sh
gea boards show viewe-5
gea flash --board viewe-5 --app sky-hop
```

Use the on-screen arrows to move. Slide from an arrow to Jump and collect a coin.

## More projects

- [Weather](https://github.com/geastack/examples/tree/main/apps/weather) — Browse a forecast and connect Wi-Fi for live data.
- [Stopwatch](https://github.com/geastack/examples/tree/main/apps/stopwatch-jsx) — Time a run and record laps.
- [Ember](https://github.com/geastack/demos/tree/main/apps/ember) — Explore a simulated oven and recipe timers.
- [Nimbus](https://github.com/geastack/demos/tree/main/apps/nimbus) — Scrub through the hourly weather scenes.

Browse [GeaStack Examples](https://github.com/geastack/examples/tree/main/apps) and [GeaStack Demos](https://github.com/geastack/demos#readme).

[All VIEWE boards](../)

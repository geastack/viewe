# VIEWE UEP4S070H1024V600C-WBA (ESP32-P4)

7 inch MIPI DSI LCD (1024 × 600) · 16 MB flash · [Board definition](https://github.com/geastack/targets/blob/main/targets/esp32-p4/viewe/uep4s070h1024v600c-wba.json)

Look for **UEP4** and **WBA** on the label. This 1024 × 600 model uses the P4 MIPI DSI driver. The 5-inch S3 firmware drives a different display bus.

## Start with [SVG Charts](https://github.com/geastack/examples/tree/main/apps/svg-charts)

Use Node.js 24 LTS, npm, Git and a USB data cable. Run these commands in the directory where you want the new project.

```sh
npm i -g @geastack/cli
gea create svg-charts --example svg-charts --yes
cd svg-charts
gea setup
```

Choose **Known supported board**, then **VIEWE UEP4S070H1024V600C-WBA (ESP32-P4)**. Accept `viewe-7` as the alias and identify the connected board by its USB serial number. Install ESP-IDF 6.1.1 when the setup wizard offers it. If you already registered the board, skip setup.

Check that the saved target is `esp32-p4-viewe-uep4s070h1024v600c-wba`. Flashing replaces the installed firmware, so save any firmware you need before continuing.

```sh
gea boards show viewe-7
gea flash --board viewe-7 --app svg-charts
```

Watch the Throughput trace scroll as new samples arrive. Check that the line stays inside its chart.

## CrowPanel demo on VIEWE

The [local demo](./crowpanel-demo/) adapts the [Elecrow CrowPanel 7-inch factory demo](https://github.com/geastack/elecrow/tree/main/7.0/factory_code) to this 1024 × 600 display. It keeps the original CrowPanel splash screen, touch test and widgets.

After registering `viewe-7`, run these commands from this board directory in a clone of the VIEWE repository.

```sh
cd crowpanel-demo
npm ci
gea flash --board viewe-7 --app crowpanel-demo
```

## More projects

- [Sky Hop](https://github.com/geastack/examples/tree/main/apps/sky-hop) — Use the on-screen arrows to move.
- [Tic-Tac-Toe](https://github.com/geastack/examples/tree/main/apps/tic-tac-toe) — Take turns tapping empty squares.
- [Ripple](https://github.com/geastack/demos/tree/main/apps/ripple) — Move a finger through a fluid simulation.
- [Wander](https://github.com/geastack/demos/tree/main/apps/wander) — Browse a travel carousel.

Browse [GeaStack Examples](https://github.com/geastack/examples/tree/main/apps) and [GeaStack Demos](https://github.com/geastack/demos#readme).

[All VIEWE boards](../)

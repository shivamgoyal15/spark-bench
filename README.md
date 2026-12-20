# Circuit Lab

A circuit simulator that runs entirely in the browser. Build a circuit by dragging parts onto the board and wiring them up, then press play and watch it run on a real transient solver.

![Circuit Lab with an Arduino oscilloscope example](docs/screenshot.png)

## What it can do

- **Parts:** battery, AC source, current source, sweep source, resistor, potentiometer, capacitor, inductor, diode, LED, NPN and PNP transistors, N and P MOSFETs, N and P JFETs, op-amp, controlled sources, rotary encoder, TFT display, Arduino Uno, breadboard, voltmeter, ammeter, oscilloscope and ground.
- **Arduino sketches really run.** A small C interpreter runs the code you write (pinMode, digitalWrite, analogRead, TFT drawing and so on), so the sketch decides what the circuit does.
- **Breadboard.** Holes in the same strip are joined, like the real thing.
- **21 ready-made examples** with a step by step explanation and the equations for each.
- Wires can start and end anywhere, boxes can select and move whole circuits, and the board has a snap grid with alignment guides.

## Run it

It is one file with no build step and no server. Open `index.html` in a browser.

The equations in the Explain tab load KaTeX from a CDN, so an internet connection is needed for those.

## Put it online with GitHub Pages

1. Create a new repository on GitHub and upload these files.
2. Open **Settings > Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, pick the `main` branch and the `/ (root)` folder, then save.
4. After a minute the site is live at `https://YOUR-NAME.github.io/YOUR-REPO/`.

## Notes

- Everything is simulated in the browser. There is no backend and nothing is sent anywhere.
- The solver is a square-law and Ebers-Moll level model. It is meant for learning, not for sign-off of a real design.

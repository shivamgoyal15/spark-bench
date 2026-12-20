# SparkBench

A circuit simulator that runs entirely in the browser. Build a circuit by dragging parts onto the board and wiring them up, then press play and watch it run on a real transient solver.

![SparkBench running a bridge rectifier with a filter](docs/screenshot.png)

## What it can do

- **Parts:** battery, AC source, current source, sweep source, resistor, potentiometer, capacitor, inductor, diode, Zener diode, LED, photodiode, LDR, bulb, switch and push button, transformer (centre-tapped), 555 timer, NPN and PNP transistors, N and P MOSFETs, N and P JFETs, op-amp, controlled sources, rotary encoder, TFT display, Arduino Uno, breadboard, voltmeter, ammeter, oscilloscope and ground.
- **Arduino sketches really run.** A small C interpreter runs the code you write (pinMode, digitalWrite, analogRead, TFT drawing and so on), so the sketch decides what the circuit does.
- **Breadboard.** Holes in the same strip are joined, like the real thing.
- **20 ready-made examples** with a step by step explanation and the equations for each.
- Wires can start and end anywhere, boxes can select and move whole circuits, and the board has a snap grid with alignment guides.

## Run it

The site has two pages: `index.html` is the landing page and `bench.html` is the simulator itself (one file, no build step, no server). Open `index.html` to start, or open `bench.html` to go straight to the bench.

The equations in the Explain tab load KaTeX from a CDN, so an internet connection is needed for those.

## Put it online with GitHub Pages

1. Create a new repository on GitHub and upload these files.
2. Open **Settings > Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, pick the `main` branch and the `/ (root)` folder, then save.
4. After a minute the site is live at `https://YOUR-NAME.github.io/YOUR-REPO/`.

## Notes

- Everything is simulated in the browser. There is no backend and nothing is sent anywhere.
- The solver is a square-law and Ebers-Moll level model. It is meant for learning, not for sign-off of a real design.

## Saving your work

Nothing is saved by itself. Open the three-dots menu and:

- **Save circuit…** keeps the circuit in your browser under a name you choose.
- **Saved circuits** lists them. You can **Open**, **Download** or **Delete** each one, and save new ones. Saved circuits stay on your device and are lost if you clear the browser's site data.
- **Download circuit (.json)** saves a file you can keep or move to another device, and **Open a circuit file** loads one back.
- **Download board picture (PNG)** and **Download schematic (PNG)** make high resolution pictures, at least 3200 pixels wide, for lab reports.

## Licence and credits

SparkBench is free software under the [MIT licence](LICENSE). Copyright (c) 2026 Shivam Goyal.

- Built with AI assistance: Shivam Goyal designed and directed the project, and the code was written with the help of Claude, an AI model made by Anthropic. The author tested it and is responsible for it.
- Fonts: Roboto and Roboto Mono (Apache 2.0), loaded from Google Fonts.
- Equations: KaTeX (MIT), loaded from cdnjs.
- SparkBench is an independent project. It is not affiliated with, or endorsed by, Arduino, Wokwi, Tinkercad or any other product named here. Those names belong to their owners and are used only to say what the simulator is compatible with.

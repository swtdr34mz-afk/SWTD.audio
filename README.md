# SWTD AUDIO

Homepage for the SWTD AUDIO tools — small, focused tools for music makers.

Live: https://swtdr34mz-afk.github.io/SWTD.audio/

## Tools
- **W1R3D** — DAWless Setup Planner · https://swtdr34mz-afk.github.io/W1R3D/
- **H4ND** — Your hand is the controller: webcam hand tracking for every synth (app + H4ND LINK plugin) · https://swtdr34mz-afk.github.io/H4ND/
- **0MN1** — One interface, every synth (editor & librarian in the browser) · https://swtdr34mz-afk.github.io/0MN1/
- **BR41NROD** — The brain of your DAWless rig · https://github.com/swtdr34mz-afk/BR41NROD
- **D1Y** — DIY synth workbench: build modules part by part, in the browser · https://swtdr34mz-afk.github.io/D1Y/
- **V0LN4** — Live visual plugin · https://github.com/swtdr34mz-afk/V0LN4
- **T0X1C** — Performance step sequencer · https://github.com/swtdr34mz-afk/T0X1C
- **R3W1ND** — The recorder that never misses the best jam · https://github.com/swtdr34mz-afk/R3W1ND
- **PUMP3** — Sidechain for hardware, no compressor · https://github.com/swtdr34mz-afk/PUMP3
- **CL0N3** — Your hardware as a sample instrument · https://github.com/swtdr34mz-afk/CL0N3
- **C0PYC4T** — The synth profiler · https://github.com/swtdr34mz-afk/C0PYC4T
- **R3PL1C4** — Sound design training · https://github.com/swtdr34mz-afk/R3PL1C4
- **SYNC0P** — Measures how late every device plays · https://github.com/swtdr34mz-afk/SYNC0P
- **V0LT** — The Eurorack bridge: MIDI to calibrated CV, gates and clock · https://github.com/swtdr34mz-afk/V0LT
- **SL1D3** — One fader, every device · https://github.com/swtdr34mz-afk/SL1D3
- **M1CR0** — Microtuning for every synth · https://github.com/swtdr34mz-afk/M1CR0

The tools are also in **P0RT4L**, the hub that installs and updates them (https://github.com/swtdr34mz-afk/P0RT4L):
it reads every `<article class="tool">` with `data-repo="REPO"` (a download from that repo's newest release) or
`data-web="URL"` (opened in the browser) from this page.

## Add a new tool
In `index.html`, copy the `<article class="tool">` block, bump the number, swap name, text, links and screenshot (`assets/`). Keep `data-repo` (or `data-web`), so P0RT4L lists it.

Deploys automatically to GitHub Pages on every push to `main`.

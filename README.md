# DC Circuit Simulator

A DC circuit simulator that runs in a web browser (plain HTML, CSS and JavaScript).

Live link: https://mabdullahw142.github.io/DC-Circuit-Simulator/

## Current stage: Editor

- Schematic editor: place a source, resistors, ground, ammeter, voltmeter and switch on a grid, with straight or diagonal wires
- Wires stop at part ends, drag, rotate, delete, copy and paste, undo and redo, zoom and fit to screen
- Set values with a unit dropdown (mV, V, kV, mΩ, Ω, kΩ, MΩ)
- Run: nodal analysis gives every node voltage, voltage across, current and power
- Clear errors for a missing ground, floating node, open circuit and shorted source. A loose branch is marked with a red ring and the rest is still solved
- Save and load many circuits in the browser, example circuits, export a picture or PDF with the results, share, dark and light mode

## Progress

- [✅] Setup: series circuit, 12 V with two 1 kΩ gives 6 mA
- [✅] Solver: series, parallel, mixed and bridge circuits solved
- [✅] Editor: full editor with save, load, export and examples
- [ ] Animation
- [ ] Finish

Built with an AI assistant. See PROMPTS.md.

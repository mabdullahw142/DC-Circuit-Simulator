# DC Circuit Simulator

A DC circuit simulator that runs in a web browser (plain HTML, CSS and JavaScript).

Live link: https://mabdullahw142.github.io/DC-Circuit-Simulator/

## Current stage: Animation

- Moving current dots run along the wires and parts. More current means faster dots. Switch between conventional and electron flow, and pause the animation
- Wires are coloured by the supply: the + side is red, the − side is black, and the ground symbol is yellow. Other wires keep the normal colour
- Probe tool reads the voltage at any point. A live slider changes a value while the circuit is running
- Switch can be flipped while the circuit runs and the result updates at once
- Graph: plot a current or voltage while one value changes, with a marker for the circuit as it is now
- Show math: node equations and the matrix the solver builds
- Brightness slider and a Dark/Light button
- Schematic editor, nodal-analysis solver with clear errors, save and load, example circuits, export a picture or PDF with the results

## Progress

- [✅] Setup: series circuit, 12 V with two 1 kΩ gives 6 mA
- [✅] Solver: series, parallel, mixed and bridge circuits solved...
- [✅] Editor: full editor with save, load, export and examples...
- [✅] Animation: moving current dots, direction ,wire colours, probe, graph...
- [ ] Finish

Built with an AI assistant. See PROMPTS.md.

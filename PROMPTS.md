# Prompt log

AI assistant: Claude

| # | Date | Prompt | Did it work? |
|---|------|--------|--------------|
| 1 | 4 Dec 2026 | "Build a single-page web app in plain HTML, CSS and JavaScript. Show a grid where I can place a DC voltage source, resistors, a ground and wires, connect them, and set their values. Add a Run button that solves the circuit with nodal analysis and prints every node voltage and branch current. Start with the simplest version that works for one source and two resistors in series, and explain the code structure before writing it." | Yes. Tested with a 12 V source and two 1 kΩ resistors in series: current = 6 mA, voltage between the resistors = 6 V. Matches the hand calculation I = 12 / (1000 + 1000) = 6 mA. |
| 2 | 4 Dec 2026 | "The source and resistor numbers (V1, R1, R2) do not show on the circuit. Add them." | Yes. V1, R1 and R2 now show on the circuit. |

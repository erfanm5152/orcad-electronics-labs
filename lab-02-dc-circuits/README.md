# Lab 2: DC Circuits

Four Capture projects from the lab on Ohm's law, voltage division, and current division. Their folders preserve the original section numbers, and the archived PSpice profiles are beside the schematics.

The voltage-divider example uses 680 Ω, 1 kΩ, and 5.6 kΩ in series with a 15 V supply. The original bias-point capture and lab report show approximate voltage drops of 1.40 V, 2.06 V, and 11.54 V.

![Voltage-divider schematic and simulated node voltages from the original report](voltage-divider.png)

## Problems and solutions by project

| Project | Circuit task | Expected check |
| --- | --- | --- |
| [2-1](2-1/first_project.opj) | Sweep a current source through a 1 kΩ resistor | The archived DC sweep runs from 1 to 8 mA. Ohm's law gives a node voltage from 1 to 8 V. |
| [2-2](2-2/2.opj) | Determine series voltage division from the three resistor values | Divide 15 V in proportion to 680 Ω, 1 kΩ and 5.6 kΩ. The archived image shows the three drops. |
| [2-3](2-3/3.opj) | Calculate branch currents from a 3 V source across three parallel resistors | Applying `I = V/R` gives about 4.41 mA, 3.00 mA and 0.54 mA in the 680 Ω, 1 kΩ and 5.6 kΩ branches. |
| [2-4](2-4/4.opj) | Find the common node voltage with two sources and three resistors | Write current balance around the 5.6 kΩ load node. With +3 V and −1.5 V on the other sides of the 1 kΩ and 2.2 kΩ resistors, the node is about 1.42 V. |

The tabulated checks come from the bundled netlists and circuit equations. The image above is the saved PSpice output.

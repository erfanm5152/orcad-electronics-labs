# Lab 3: Network Equivalents

The four original Capture projects accompany the lab on Thevenin and Norton equivalents. The original report shows a DC bias-point example and a sinusoidal transient example.

Open the corresponding `.opj` and create a Bias Point or Time Domain profile in PSpice as needed. The archived lab 3 directories contain schematics and Capture projects.

| DC operating point | Transient example |
| --- | --- |
| ![The equivalent circuit and its approximately 19.51 mA simulated bias current](dc-equivalent.png) | ![Transient current trace from the equivalent circuit](transient-response.png) |

## Problem and solution

Find a compact model that reproduces the voltage and current seen at the load terminals. Use the open-circuit voltage as the Thevenin source. Determine the equivalent resistance with independent sources suppressed, or from the ratio of the open-circuit voltage to the short-circuit current. The Norton form uses that equivalent resistance in parallel with a current source of `Vth/Rth`.

Open the [3-1](3-1/3-1.opj), [3-2](3-2/3-2.opj), [3-4](3-4/3-4.opj) and [3-6](3-6/3-6.opj) schematics to compare the archived configurations. For the DC comparison, place a current marker at the common load and compare its bias current. For the transient comparison, use the same load, initial assumptions and time axis when comparing the waveform. The two report images above show the measurements retained from the original submission.

## Check the archived DC result

The pictured loop contains an 11.28 V source and a 578.165 Ω resistance. Ohm's law gives `11.28 / 578.165 ≈ 0.01951 A`, which agrees with the 19.51 mA bias-current labels. In a Norton conversion of those same source and resistance values, that number is the current-source magnitude and the resistance moves to a parallel branch. Comparing either equivalent with the original circuit requires the same terminals and load.

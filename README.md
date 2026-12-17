# Transistor-Level LDO Regulator (5 V → 3.3 V)

Final project for Stanford EE114 (Fundamentals of Analog Integrated Circuit Design), Fall 2026. A cascoded-OTA error amplifier drives a large PMOS pass device through a source-follower buffer, with two RC compensation branches. Simulated in HSPICE.

The project's figure of merit (FoM, in dB) is the worst-case PSRR from 1 kHz to 1 MHz minus 20·log₁₀ of the normalized product (droop + overshoot) × load regulation × quiescent current² × total area, so higher is better.

**Simulated results:** FoM = 104.52 dB · quiescent current 68.38 µA (no load) · phase margin 64.5° / 69.9° at 1 mA / 10 mA load

[Read the report (PDF)](ee114-ldo-report.pdf): sized schematic, simulation plots, and design choices.

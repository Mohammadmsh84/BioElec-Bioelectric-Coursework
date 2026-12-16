# Biosignal Acquisition, Filtering, and Amplification

## Exercises and worked conclusions

1. **Biosignal acquisition.** The assignment compares EMG, ECG, EEG, and EOG by origin, expected signal amplitude, bandwidth, and sampling requirement. For bandlimited inputs, the theoretical Nyquist threshold is twice the upper band edge. Practical acquisition also needs anti-alias filtering and a transition band.
2. **EOG front end.** The design targets a nominal 0.1–50 Hz band using high-pass coupling, a non-inverting amplifier, and low-pass filtering. The report shows the design and its AC response. The archived Draft5 schematic is a distinct OP07 AC-sweep snapshot. Its component values and gain should be read directly from the schematic when reproducing that run.
3. **EEG band-pass filter.** Cascaded RC high-pass and low-pass stages target 0.5–100 Hz. The unbuffered realization permits interstage loading. Adding a voltage follower lowers the source impedance seen by the second stage.
4. **MOSFET stage.** Solve the DC bias and test the assumed operating region, derive the small-signal gain, and find the drain resistance at the saturation boundary. The equivalent circuit is included below.
5. **Driven right leg.** The theoretical common-mode loop senses common-mode voltage, inverts it, and feeds it back through a current-limiting path. The solution discusses common-mode rejection and the role of the return path.

## Simulation

Open Draft5.asc in LTspice and execute its AC sweep. The archived RAW files contain the frequency sweep and the operating point. The supplied figures document the other circuit arrangements and response plots from the submission. These circuits are coursework models for simulation and bench analysis.

## Files

- [assignment.pdf](assignment.pdf) · Original problem statement
- [worked-solution.pdf](worked-solution.pdf) · Submitted worked solutions
- [worked-solution.tex](worked-solution.tex) · Editable XeLaTeX source
- [Sim1.png](Sim1.png) · EOG amplifier AC sweep
- [Sim2.png](Sim2.png) · EOG conditioning circuit schematic
- [Sim3.png](Sim3.png) · EEG passband frequency response
- [Sim4.png](Sim4.png) · Unbuffered EEG band-pass filter
- [Sim5.png](Sim5.png) · Buffered EEG band-pass filter
- [Sim6.jpg](Sim6.jpg) · MOSFET small-signal equivalent circuit
- [Draft5.asc](Draft5.asc) · LTspice schematic
- [Draft5.raw](Draft5.raw) · Saved simulation trace
- [Draft5.op.raw](Draft5.op.raw) · Saved operating-point results
- [Draft5.log](Draft5.log) · Original LTspice run log
- [Draft6.plt](Draft6.plt) · LTspice plot settings

The worked-solution source uses XeLaTeX with xepersian and the Arad font. Keep the image files next to the source when rebuilding.

## Output gallery

**EOG amplifier AC sweep**

![EOG amplifier AC sweep](Sim1.png)

**EOG conditioning circuit schematic**

![EOG conditioning circuit schematic](Sim2.png)

**EEG passband frequency response**

![EEG passband frequency response](Sim3.png)

**Unbuffered EEG band-pass filter**

![Unbuffered EEG band-pass filter](Sim4.png)

**Buffered EEG band-pass filter**

![Buffered EEG band-pass filter](Sim5.png)

**MOSFET small-signal equivalent circuit**

![MOSFET small-signal equivalent circuit](Sim6.jpg)

**Worked solution, page 1**

![Worked solution, page 1](solution-page-01.png)

**Worked solution, page 2**

![Worked solution, page 2](solution-page-02.png)

**Worked solution, page 3**

![Worked solution, page 3](solution-page-03.png)

**Worked solution, page 4**

![Worked solution, page 4](solution-page-04.png)

**Worked solution, page 5**

![Worked solution, page 5](solution-page-05.png)

**Worked solution, page 6**

![Worked solution, page 6](solution-page-06.png)

**Worked solution, page 7**

![Worked solution, page 7](solution-page-07.png)

**Worked solution, page 8**

![Worked solution, page 8](solution-page-08.png)

**Worked solution, page 9**

![Worked solution, page 9](solution-page-09.png)

**Worked solution, page 10**

![Worked solution, page 10](solution-page-10.png)

**Worked solution, page 11**

![Worked solution, page 11](solution-page-11.png)

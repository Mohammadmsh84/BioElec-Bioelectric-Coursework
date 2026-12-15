# Switched Capacitors, Data Converters, and Isolation

## Exercises and worked conclusions

1. **Switched-capacitor filter.** A switched capacitor transferring charge once per cycle behaves, in the averaged model, as $R_{eq}=1/(f_s C)$. With the hold capacitor, the low-pass response is $1/(1+sR_{eq}C_H)$.
2. **Three-bit flash ADC.** Seven comparators receive thresholds from eight equal resistors between ground and the reference. The comparator bank produces a thermometer code for the binary encoder. The schematic below shows the ladder and comparator connections.
3. **ECG instrumentation stage.** Trace the input RC network, diode clamps, instrumentation-amplifier stages, and driven-right-leg common-mode loop. The original worksheet shows the circuit used for the component-by-component analysis.
4. **Optical isolation and PWM.** An LED and photodetector transmit the switching information across an isolation barrier. The answer discusses analog carrier comparison, digital timers, and pulse-density modulation as related ways to represent an analog quantity with switching.
5. **Quantization.** An ideal 8-bit converter with a 5 V reference has a 19.53125 mV LSB. Map the given inputs to codes using the transfer convention in the worked solution.
6. **Astable op-amp circuit.** Positive feedback fixes the Schmitt thresholds and the RC path drives the capacitor voltage toward the output rails. Threshold crossings toggle the output. The derivation relates the timing to the resistor ratio and RC constant.

## Files

- [assignment.pdf](assignment.pdf) · Original problem statement
- [worked-solution.pdf](worked-solution.pdf) · Submitted worked solutions
- [worked-solution.tex](worked-solution.tex) · Editable XeLaTeX source
- [Circuit.jpg](Circuit.jpg) · Three-bit flash ADC, comparator ladder and encoder

The worked-solution source uses XeLaTeX with xepersian and the Arad font. Keep the image files next to the source when rebuilding.

## Output gallery

**Three-bit flash ADC, comparator ladder and encoder**

![Three-bit flash ADC, comparator ladder and encoder](Circuit.jpg)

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

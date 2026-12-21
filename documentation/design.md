# Timing and component selection

![LM555 astable circuit and six parallel LEDs](../images/timer.png)

The timing capacitor C1 charges through R1 and R2, then discharges through R2. The extra resistance during charging makes the LED on-time slightly longer than the off-time.

| Quantity | Calculation | Nominal result |
|---|---|---:|
| On-time | 0.693 × (10.7 kΩ + 83.7 kΩ) × 2.7 µF | 176.6 ms |
| Off-time | 0.693 × 83.7 kΩ × 2.7 µF | 156.6 ms |
| Frequency | 1 / (on-time + off-time) | 3.00 Hz |
| Duty cycle | on-time / (on-time + off-time) | 53.0% |

These are design estimates. Component tolerances affect the assembled board’s timing.

R3 limits the total current through the parallel LEDs. Assuming 3.6 V at the timer output under load and 1.9 V across the LEDs, a 30 mA total target gives (3.6 − 1.9) / 0.030 ≈ 56.7 Ω. Individual LED currents can vary with forward voltage.

C2 (10 nF) filters the control pin. C3 (100 nF) and C4 (1 µF) decouple the 5 V supply.

## USB-C input

![USB-C power input with independent CC pull-downs](../images/usb-c.png)

R4 and R5 connect CC1 and CC2 separately to ground. The six unused contacts are A6/B6, A7/B7 and A8/B8. They account for the six unconnected pins in the design check.

## Custom timer footprint

![SOIC-8 package aligned with the footprint in Altium](../images/package.png)

I used the [TI LM555 datasheet](https://www.ti.com/lit/ds/symlink/lm555.pdf) for the pin assignments, timing equations and SOIC-8 land pattern.

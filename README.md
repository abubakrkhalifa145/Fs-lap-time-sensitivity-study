# Lap-time sensitivity study of a 2027 Formula Student combustion car

A lap-time sensitivity study of a Formula Student 2027 combustion car (Honda CBR600RR, 20 mm restrictor) in OptimumLap. A baseline car and 18 single-change variants were run through all four dynamic events and scored with the FS 2027 rules. Lateral grip was the top lever at 39.4 points per 0.1, ahead of mass at 11.3 points per 10 kg.

**Full report:** [Lap-time-sensitivity-study-Abubakr_Khalifa.pdf](report/Lap-time-sensitivity-study-Abubakr_Khalifa.pdf)

![Change in points against the baseline car, by event](figures/points-by-event.png)

## Key findings

| Design change | Value (dynamic points) |
| --- | --- |
| Lateral grip, per +0.1 friction coefficient | +39.4 |
| Mass, per 10 kg saved | +11.3 |
| Simple wing kit, against no wings | +10.2 |
| Longitudinal grip, per +0.1 | +8.8 |
| Larger aero kit with undertray (ClA 3.0 / 3.5) | +7.6 / +12.0 |
| Engine torque, per 10 % | +4.6 |
| Drag, 10 % reduction | +3.7 |
| Shorter / taller sprockets | +2.1 / −2.9 |
| 10 inch wheels instead of 13 inch | −0.8 |

- **Lateral grip leads** because Formula Student tracks are tight and slow. The car spends most of each lap cornering, and corner speed grows with the square root of grip.
- **Mass is the only change that improves every event.** A lighter car gains grip through tyre load sensitivity, accelerates harder and burns less fuel.
- **Fuel limits aerodynamics.** On lap time alone the wing kit is worth 27.9 points, but its drag and extra fuel use reduce that to 10.2.

## Method

1. **Baseline car (B0):** a 315 kg rear-drive car with a restricted Honda CBR600RR, a simple front and rear wing kit and 13 inch tyres. Every input comes from published Formula Student data (see the report).
2. **Variants:** 18 runs, each changing one parameter: mass, lateral and longitudinal grip, engine torque, drag, aero kit size, sprockets and wheel size.
3. **Simulation:** all 19 cars ran acceleration, skidpad, autocross and endurance in OptimumLap, a quasi-steady-state point-mass lap simulator (76 simulations).
4. **Scoring:** times and fuel use were converted into points with the FS Rules 2027 formulas, with B0 anchored to fourth-place pace at FS Austria 2026. Out of 525 dynamic points, B0 scores an estimated 352.4.
5. **Verification:** a hand calculation of the skidpad (4.64 s) agrees with OptimumLap (4.70 s), and the scoring formulas reproduce published FS Austria 2026 scores.

### Baseline car

| Parameter | Value |
| --- | --- |
| Mass, including driver | 315 kg |
| Engine | Honda CBR600RR, 20 mm restrictor, 59.7 kW peak |
| Drag / downforce coefficient, frontal area | 1.30 / 2.03, 1.10 m² |
| Tyre radius | 0.254 m (13 inch) |
| Longitudinal and lateral friction | 1.6, 1.6 (load sensitivity 0.004) |
| Final drive | 6.333 |
| Drivetrain efficiency | 80 % |

<p>
  <img src="figures/engine-torque-power.png" alt="Engine torque and power against engine speed for B0" width="49%">
  <img src="figures/traction-model.png" alt="Traction model for B0" width="49%">
</p>

## Repository contents

```
├── README.md
├── report/
│   └── Lap-time-sensitivity-study-Abubakr_Khalifa.pdf   Full technical report
├── data/
│   ├── lap-time-sensitivity-results.xlsx                  Inputs, all 19 runs, points and summary
│   └── tractive-effort-analysis.xlsx                      Tractive force per gear and traction model for B0
└── figures/
    ├── points-by-event.png
    ├── engine-torque-power.png
    └── traction-model.png
```

## Limitations

- OptimumLap treats the car as a single point mass, with no load transfer, centre-of-gravity height or wheel inertia, so absolute times are optimistic and the value of mass is probably understated.
- The torque curve is provisional, and the longitudinal friction of 1.6 is optimistic.
- Endurance was represented by a single lap, and changes were never combined.
- The points rank design changes against each other; they are not a prediction of a real score.

## Tools

OptimumLap · Microsoft Excel · FS Rules 2027 v1.0

## Author

**Abubakr Khalifa**

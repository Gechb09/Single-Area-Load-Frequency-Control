# Single-Area Load Frequency Control in Simulink

A Simulink model of primary (droop) frequency control for a single-area power system, checked against the analytical steady-state result.

![Scope output](images/scope.png)

## Objective

Keep system frequency near nominal after a sudden load change. This project models the governor, turbine and power system, applies a step load disturbance, and verifies the simulated frequency deviation against theory.

## System model

![Simulink block diagram](images/model.png)

| Block | Transfer function | Parameter |
|---|---|---|
| Governor | 1 / (0.2s + 1) | Tg = 0.2 s |
| Turbine | 1 / (0.5s + 1) | Tt = 0.5 s |
| Power system | 1 / (10s + 0.8) | M = 10 s, D = 0.8 pu/pu |
| Droop feedback | 20 | 1/R, R = 0.05 pu |
| Load disturbance | Step at t = 1 s | ΔP_L = 0.2 pu |

Closed-loop response to a load change:

```
Δf(s)        -1 / (Ms + D)
-------  = ----------------------------------------
ΔP_L(s)    1 + (1/R) / ((Tg s + 1)(Tt s + 1)(Ms + D))
```

## Analytical check

For a step load change, the final value theorem gives:

```
Δf_ss = -ΔP_L / (D + 1/R) = -0.2 / (0.8 + 20) ≈ -0.0096 pu
```

The simulation settles at about **-9.6 × 10⁻³ pu**, which matches.

## Results

| Metric | Value |
|---|---|
| Disturbance applied | t = 1 s |
| Peak deviation | about -14.8 × 10⁻³ pu at t ≈ 2.2 s |
| Steady-state deviation | -9.6 × 10⁻³ pu (matches theory) |
| Overshoot relative to final value | about 54% |
| Settling time | about 8 to 9 s |

## Discussion

The frequency settles at a nonzero value because this model has only primary control. Droop action arrests the frequency drop, but only an integral (secondary/AGC) loop can return the deviation to zero. A larger droop gain 1/R reduces the steady-state error but makes the response more oscillatory.

## Planned extensions

- [ ] Add integral control (AGC) so Δf returns to 0
- [ ] Compare R = 0.03, 0.05 and 0.08 on one plot
- [ ] Tune a PI/PID controller
- [ ] Add a generation rate constraint
- [ ] Extend to two areas with a tie-line

## Repository contents

```
.
├── lfc_single_area.slx   # Simulink model
├── images/
│   ├── model.png
│   └── scope.png
└── README.md
```

## How to run

1. Open `lfc_single_area.slx` in MATLAB/Simulink (note your version here).
2. Set the stop time to 10 s.
3. Run the model and open the scope.

## Author

Your name · [LinkedIn](#) · [Email](#)

# Electric Injection Moulding Machine: PLC and HMI Control

Ladder logic and a touch-panel HMI that run a complete injection moulding cycle, from material check to part ejection, on a Mitsubishi FX5U PLC. The project runs entirely in simulation, so no hardware is needed to try it.

**🏆 2nd place, PLC Expo, Industria Academia Conclave (October 2026)**

| | |
|---|---|
| **PLC** | Mitsubishi MELSEC iQ-F FX5U |
| **PLC software** | GX Works3 (ladder), GX Simulator3 |
| **HMI** | GOT2000 series, GT2107-W (800 × 480) |
| **HMI software** | GT Designer3, GT Simulator3 |

## Features

- **Automatic 9-step cycle.** Each step is a latched bit with its own timer. The cycle repeats until it is stopped or a fault occurs.
- **Product recipes.** Selecting Spoon or Cup loads all 11 timer values. Recipes can't be changed while a cycle is running.
- **Start interlock popups.** If START is pressed with the hopper empty or the door open, the HMI shows which condition is missing.
- **Fault handling.** A stop, E-stop, open door, empty hopper or stuck cycle clears every step, and the machine stays stopped until reset.
- **Password protection** for critical functions.
- **Animated machine view** showing the mould, screw and ejector moving with the cycle.
- **Alarm screen** with active alarms, history, acknowledge and fault reset.
- **Part counter** with reset.

## Process sequence

```mermaid
flowchart LR
    A[Material check] --> B[Heating]
    B --> C[Mould close]
    C --> D[Injection]
    D --> E[Holding pressure]
    E --> F[Cooling and plasticizing]
    F --> G[Mould open]
    G --> H[Ejector forward]
    H --> I[Ejector return]
    I -->|Count part, repeat| A
```

Plasticizing runs in parallel with cooling. The mould opens only when both timers are done.

### Recipe timings

| Step | Timer | Preset register | Spoon | Cup |
|---|---|---|---:|---:|
| Material check | T0 | D300 | 2 s | 2 s |
| Heating | T1 | D301 | 8 s | 10 s |
| Mould close | T2 | D302 | 3 s | 3 s |
| Injection | T3 | D303 | 4 s | 5 s |
| Holding pressure | T4 | D304 | 2 s | 3 s |
| Cooling | T5 | D305 | 8 s | 10 s |
| Plasticizing (parallel) | T6 | D306 | 5 s | 6 s |
| Mould open | T7 | D307 | 3 s | 3 s |
| Ejector forward | T8 | D308 | 2 s | 2 s |
| Ejector return | T9 | D309 | 2 s | 2 s |
| **Total cycle** | | | **34 s** | **40 s** |
| Cycle watchdog | T10 | D310 | 40 s | 50 s |

Registers hold values in 100 ms units, so `20` means 2 s. The recipe tables are stored in D400–D410 (Spoon) and D420–D430 (Cup).

## I/O table

### Inputs

| Address | Label | Device | Description |
|---|---|---|---|
| X0 | `Start_PB` | Push button, NO | Start |
| X1 | `Stop_PB` | Push button, NC | Stop (ON = healthy) |
| X2 | `EStop` | Emergency stop, NC | Emergency stop (ON = healthy) |
| X3 | `Reset_PB` | Push button, NO | Fault reset |
| X4 | `Hopper_Level` | Level sensor | ON = material present |
| X5 | `Door_Closed` | Door switch | ON = door closed |

### Outputs

| Address | Label | Description |
|---|---|---|
| Y0 | `Heater_Cont` | Barrel heater contactor |
| Y1 | `Mould_Close_Val` | Mould close |
| Y2 | `Inj_Forward` | Injection unit forward |
| Y3 | `Screw_Motor` | Screw rotation (plasticizing) |
| Y4 | `Mould_Open_Val` | Mould open |
| Y5 | `Ejector_Fwd` | Ejector forward |
| Y6 | `Ejector_Ret` | Ejector return |
| Y7 | `Lamp_Run` | Run lamp |
| Y10 | `Lamp_Fault` | Fault lamp |
| Y11 | `Lamp_NoMaterial` | Feeder empty lamp |
| Y12 | `Lamp_CycleDone` | Cycle complete lamp |

FX5U X and Y addresses are octal, so Y10 follows Y7.

## Interlocks and faults

**Interlocks**

- Mould close and mould open can never be ON together.
- Injection runs only while the mould-close output is ON.
- The ejector moves only while the mould-open output is ON.
- The screw motor runs only when there is material in the hopper.

**Conditions that trip a fault**

- Stop, E-stop or door signal lost during a cycle
- Hopper empty during material check or cooling
- Cycle time longer than the watchdog preset

## HMI screens

| Screen | Purpose |
|---|---|
| **Main** | Machine animation, live status, start, stop and reset |
| **Settings** | View and edit the timer presets |
| **Recipe** | Select Spoon or Cup and compare their timings |
| **Alarms** | Active alarms, history, acknowledge and fault reset |

<!-- Add screenshots to an images folder, then move these lines out of this comment:
![Main screen](images/main-screen.png)
![Recipe screen](images/recipe-screen.png)
![Alarm screen](images/alarm-screen.png)
-->

## Run the simulation

1. Clone or download this repository.
2. Open the PLC project in GX Works3, convert it, and start GX Simulator3.
3. Open the HMI project in GT Designer3 and start GT Simulator3, connected to GX Simulator3.
4. Turn ON **X1**, **X2** and **X5**. They must be ON for the machine to be healthy.
5. Turn ON **X4** to simulate material in the hopper.
6. Select a recipe, then pulse **X0** to start.
7. To test a fault, turn X5 OFF during a cycle. Turn it back ON and pulse **X3** to reset.

## Limitations and future work

- Movement is time-based. Real hardware would need limit switches or servo position feedback to confirm each step.
- There is no analog I/O. A thermocouple for barrel temperature and a load cell for clamping force are natural next steps.
- The E-stop and door interlock are handled in the PLC program only. A real machine also needs them hard-wired into a safety circuit.

## Author

**Pragadeesh** ([@Pragadeesh432007](https://github.com/Pragadeesh432007))
B.E. Instrumentation and Control Engineering, PSG Institute of Technology and Applied Research, Coimbatore

## Acknowledgement

Thanks to **Sivaganesh Sir** for teaching me PLC and HMI programming and guiding this project.

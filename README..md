# Emitter Follower Simulator

An interactive circuit simulator for an emitter follower (common collector) lab, using the 2SC1815 transistor. It is one HTML file written in plain JavaScript, with no build step and no libraries.

**Live page:** `https://4Cu5-creator.github.io/emitter-follower-simulator/` (works after GitHub Pages is turned on, see [INSTALL.md](INSTALL.md))

## Circuits

| Tab | Circuit | What you can try |
|---|---|---|
| Figure 1 | Emitter follower | Change every main part and compare A_V, z_in and z_out with the formulas |
| Figure 2 | AC equivalent circuit | See the small-signal currents i_in, i_b, i_c and i_e |
| Figure 3 | Lab circuit | Presets for voltage gain, input impedance and output impedance |
| Figure 4 | CE amplifier + emitter follower | Switch the follower on or off and change R_L from 10 Ω to 100 kΩ |

## How to use

1. Open `index.html` in a browser.
2. Pick a circuit from the tabs.
3. Press a preset, move a slider, or type a value such as `2.2k`.
4. Read the waveforms, the results and the message under them. **Separate traces** splits v_in and v_out when they overlap.

Set β to the value you measured for your own transistor. The starting value, 150, is only an example.

## Formulas

```
r_e   = R_E // R_L
A_V   = r_e / (r_e' + r_e)
z_in  = R1 // R2 // β(r_e' + r_e)
z_out = R_E // (r_e' + (R_G // R1 // R2) / β)
r_e'  = 26 mV / I_E
```

## How it works

- Node voltages are solved with Newton–Raphson nodal analysis.
- The transistor uses the Ebers–Moll model.
- Capacitors use the backward Euler method, with 240 steps per cycle.
- A shooting method finds the steady state directly, so there is no wait for the 470 μF capacitors to charge.
- Figure 2 uses the small-signal formulas above.

The Figure 1, 3 and 4 presets were compared with ngspice at 1 kHz, using the same transistor model. The largest difference at any point was 0.07% of the peak-to-peak value.

## Limits

- The model leaves out the Early effect, junction capacitance and heating.
- V_BE is about 0.7 V at 3.4 mA. A real 2SC1815 will differ.
- 1 kHz is an assumed starting frequency.
- The results are simulated. Do not report them as measured data.

## Files

| File | Purpose |
|---|---|
| `index.html` | The simulator |
| `README.md` | Overview |
| `INSTALL.md` | Installation guide |

# CLAUDE.md - AI Assistant Guide for FCC-Fractionator

## Project Overview

This repository contains a dynamic simulation model for a **Fluid Catalytic Cracking (FCC) unit integrated with a Fractionator distillation column**. It models an industrial refinery process for petroleum cracking and product separation. The codebase is developed by the Baldea Group (University of Texas at Austin) and is licensed under MIT.

The simulation couples two major subsystems:
- **FCC Reactor**: Models the catalytic cracking reactor, regenerator, wet gas compressor, lift air blower, and associated control systems
- **Fractionator**: Models a 20-stage distillation column that separates cracked products (LPG, Light Naphtha, Heavy Naphtha, Light Cycle Oil, Slurry)

## Language and Requirements

- **Language**: MATLAB (100% of codebase, ~2,700 lines)
- **Required Toolbox**: MATLAB Optimization Toolbox (`fsolve`, `optimoptions`)
- **ODE Solver**: `ode15s` (stiff solver, part of core MATLAB)
- **No external dependencies** beyond standard MATLAB
- **No build system** - scripts run directly in the MATLAB environment

## Repository Structure

All source files are at the root level (no subdirectories):

```
FCC-Fractionator/
├── dynamic.m          # Main simulation driver (entry point)
├── FCC.m              # FCC reactor model (595 lines)
├── Fractionator.m     # Distillation column model, bottom-to-top (569 lines)
├── Fractionatori.m    # Distillation column model, top-to-bottom (542 lines)
├── Enthalpy.m         # Stage enthalpy calculations (Peng-Robinson EOS)
├── EnthalpyB.m        # Bottom stage enthalpy calculations
├── PFR.m              # Plug Flow Reactor / Riser model (RK4 integration)
├── FCND.m             # ODE15s wrapper for FCC
├── Filter.m           # First-order filter bridging FCC to Fractionator
├── zcyc.m             # Catalyst regenerator energy/mass balance
├── zposition.m        # Regenerator spatial integration (trapezoidal rule)
├── Plotall.m          # Result visualization (8 figures)
├── READ_ME.docx       # Original documentation (Word format)
├── LICENSE            # MIT License (Baldea-Group 2022)
└── CLAUDE.md          # This file
```

## Running the Simulation

The simulation is executed by calling the `dynamic()` function in MATLAB:

```matlab
[R1,R2,R3,...,time] = dynamic()
```

### Key Parameters in `dynamic.m`

| Parameter | Line | Default | Description |
|-----------|------|---------|-------------|
| `ST` | 99 | 500 | Simulation time in minutes |
| `h` | 72 | 10 | Integration time step in seconds |

### Case Studies

Commented-out sections in `dynamic.m` (lines 104-113) provide templates for:
- **Set point tracking**: Change controller setpoints at specific simulation times
- **Disturbance rejection**: Introduce feed quality (API) disturbances

To activate, uncomment the relevant block inside the main simulation loop.

### Visualization

After running `dynamic()`, execute `Plotall` to generate 8 figures:
- Figures 1-4: FCC measurements, manipulated variables, valve positions, currents
- Figures 5-8: Fractionator states, products, valve positions, setpoints

## Architecture and Code Organization

### Execution Flow

```
dynamic.m (main loop)
  ├── FCC.m (via FCND.m + ode15s)
  │   ├── PFR.m (riser/reactor kinetics)
  │   ├── zcyc.m (regenerator reactions)
  │   └── zposition.m (regenerator spatial integration)
  ├── Filter.m (FCC → Fractionator coupling)
  └── Fractionator.m / Fractionatori.m (alternating per time step)
      ├── Enthalpy.m (stage thermodynamics)
      └── EnthalpyB.m (bottom stage thermodynamics)
```

### Numerical Strategy

- **FCC subsystem**: Integrated with `ode15s` (stiff ODE solver) through the `FCND.m` wrapper
- **Fractionator subsystem**: Algebraic equations solved with `fsolve` (nonlinear solver, tolerance 1e-6)
- **Riser reactor**: Explicit Runge-Kutta 4th order integration in `PFR.m`
- **Regenerator**: Trapezoidal rule with step-doubling in `zposition.m`
- **Stability technique**: `Fractionator.m` (bottom-to-top) and `Fractionatori.m` (top-to-bottom) alternate every time step for improved convergence

### State Vectors

| Vector | Size | Contents |
|--------|------|----------|
| `xfcc` | 37 | FCC reactor states |
| `ufcc` | 15 | FCC manipulated variables (last 6 are setpoints) |
| `dist` | 4 | Disturbances: ambient temp, API, feed temp, condenser efficiency |
| `xfra` | 80 | Fractionator states: [Holdup(20); Enthalpy_L(20); Enthalpy_V(20); Liquid_flow(20)] |
| `ufra` | 40 | Fractionator NLP variables: [Vapor_flow(20); Temperature(20)] |
| `xc` | 20x10 | Liquid composition matrix (stages x components) |
| `SP` | 4 | Fractionator setpoints |

### Global Variables

The FCC subsystem uses global variables extensively for communication between `FCC.m`, `zcyc.m`, and `zposition.m`:
- `Fair, FH, vs, rhocdl, Crgc, zbed, P6, epse, Treg, Fsg`
- `Tcyc, o2cyc, cocyc, co2cyc`
- `xo2, xco, xco2`
- `Wris, Tr, Frgc, P4`
- `yp` (process measurements, 52 elements)

### Thermodynamics

- **Equation of State**: Peng-Robinson EOS (in `Enthalpy.m` and `EnthalpyB.m`)
- **Components**: 4 fixed (C1-C4) + 6 pseudo-components (C5 through VGO) with MW-dependent correlations
- **Molecular weights**: Defined in `Mwin` vector in `Fractionator.m` line 41

### Unit Conventions

- **Temperature**: Mixed units - Fahrenheit in FCC, Kelvin in Fractionator internals
- **Pressure**: psig in FCC, bar in Fractionator EOS calculations
- **Flow rates**: lb/min (FCC), kmol/h (Fractionator)
- **Conversions**: F→K: `(T - 32) * (5/9) + 273.15`; psig→bar: `/ 14.503773773`

## Testing and Validation

There is no formal test suite. Validation is performed by:

1. **Mass balance check** in `dynamic.m` (line ~173):
   ```matlab
   TMB = (ufcc(1) - (yp(35)/60 + LPGMB + LNMB + HNMB + LCOMB + SMB)) * (100/ufcc(1))
   ```
2. **Conversion tracking** (line ~174):
   ```matlab
   Conversion = ((LPGMB + LNMB + HNMB + LCOMB) / ufcc(1)) * 100
   ```
3. **Visual inspection** via `Plotall.m` output figures

## Key Conventions for AI Assistants

### Code Style
- MATLAB function files with `%` comments
- No formal documentation standard; comments describe inputs/outputs at the top of each function
- Hard-coded parameters and constants embedded directly in functions (no config files)
- Variable naming follows process engineering conventions (e.g., `Treg` = regenerator temperature, `Frgc` = regenerated catalyst flow)

### Important Considerations When Modifying Code
- **Global variables** are critical to the FCC subsystem; changes to globals in one file affect `FCC.m`, `zcyc.m`, and `zposition.m`
- **Initial conditions** in `dynamic.m` (lines 37-54) are carefully tuned; changing them may cause convergence failures
- **Alternating solver direction** (Fractionator/Fractionatori) is intentional for numerical stability - do not remove
- The **Filter.m** time constant (1800s) controls FCC-Fractionator coupling dynamics
- **fsolve tolerances** in `Fractionator.m` (line 40) affect solution accuracy and speed
- Setpoint changes should be gradual; large simultaneous changes can cause numerical instability (see `dynamic.m` header comments for guidance)

### Output Matrices
Results are stored in matrices R1-R10 (FCC) and named arrays (Fractionator). Each row corresponds to one minute of simulation time. See `dynamic.m` lines 60-69 and `Plotall.m` for the mapping of columns to process variables.

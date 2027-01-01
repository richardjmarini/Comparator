# Comparator
Discrete Comparator

## Schematics
### MainBoard
<p align="center">
  <img src="MainBoard/plots/MainBoard.svg" width="85%" alt="Main Board">
</p>

### ControlBoard
<p align="center">
  <img src="MainBoard/plots/MainBoard-ControlBoard.svg" width="85%" alt="Main Board">

### Discrete Comparator Sub-Circuits
<p align="center">
  <img src="MainBoard/plots/MainBoard-Comparator_A.svg" width="85%" alt="Comparator Sub-Circuit">
</p>
<p align="center">
  <img src="MainBoard/plots/MainBoard-Comparator_B.svg" width="85%" alt="Comparator Sub-Circuit">
</p>

### Power Supply
<p align="center">
  <img src="MainBoard/plots/MainBoard-PowerSupply.svg" width="85%" alt="Power Supply">
</p>

## Runtime & Build
  - **Ubuntu/Debian**:
    ```bash
    sudo apt install ngspice kicad
    ```
  - **Generate the Netlist**:
    ```
    kicad-cli sch export netlist \
        --format spice \
        -o MainBoard/MainBoard.cir \
        MainBoard/MainBoard.kicad_sch
    ```
  - **Run the Simulation**:
    ```
    ngspice MainBoard/MainBoard.cir
    ```

# Simulations

The following simulations demonstrate the Dual Comparator and Window Comparator operating modes under different input-normaling and threshold-source configurations.

Each simulation includes plots for Comparator A and Comparator B, showing the input signals, threshold voltages, and corresponding gate outputs.

## Dual Comparator Mode

In Dual Comparator Mode, the two comparators operate independently, each with its own threshold.

### 1. Normalled Input Signal – POT Thresholds

Signal A is normalled to Signal B. Both comparator thresholds are controlled by their respective potentiometers.

<p align="center">
  <img src="MainBoard/plots/1a_dual_norm_pot.svg" width="85%" alt="Simulation 1A - Dual Comparator, Normalled Input A, POT Threshold">
</p>

<p align="center">
  <img src="MainBoard/plots/1b_dual_norm_pot.svg" width="85%" alt="Simulation 1B - Dual Comparator, Normalled Input B, POT Threshold">
</p>

### 2. Denormalled Input Signals – POT Thresholds

Signal A and Signal B operate independently. Both comparator thresholds are controlled by their respective potentiometers.

<p align="center">
  <img src="MainBoard/plots/2a_dual_denorm_pot.svg" width="85%" alt="Simulation 2A - Dual Comparator, Denormalled Input A, POT Threshold">
</p>

<p align="center">
  <img src="MainBoard/plots/2b_dual_denorm_pot.svg" width="85%" alt="Simulation 2B - Dual Comparator, Denormalled Input B, POT Threshold">
</p>

### 5. Normalled Input Signal – CV Thresholds

Signal A is normalled to Signal B. The upper and lower thresholds are supplied by external voltage sources V2 and V3, respectively.

<p align="center">
  <img src="MainBoard/plots/5a_dual_norm_cv.svg" width="85%" alt="Simulation 5A - Dual Comparator, Normalled Input A, CV Threshold">
</p>

<p align="center">
  <img src="MainBoard/plots/5b_dual_norm_cv.svg" width="85%" alt="Simulation 5B - Dual Comparator, Normalled Input B, CV Threshold">
</p>

### 6. Denormalled Input Signals – CV Thresholds

Signal A and Signal B operate independently. The upper and lower thresholds are supplied by external voltage sources V2 and V3, respectively.

<p align="center">
  <img src="MainBoard/plots/6a_dual_denorm_cv.svg" width="85%" alt="Simulation 6A - Dual Comparator, Denormalled Input A, CV Threshold">
</p>

<p align="center">
  <img src="MainBoard/plots/6b_dual_denorm_cv.svg" width="85%" alt="Simulation 6B - Dual Comparator, Denormalled Input B, CV Threshold">
</p>

### 9. Normalled Input Signal – POT Thresholds

Signal B is normalled to Signal A. Both comparator thresholds are controlled by their respective potentiometers.

<p align="center">
  <img src="MainBoard/plots/9a_dual_norm_pot.svg" width="85%" alt="Simulation 1A - Dual Comparator, Normalled Input B, POT Threshold">
</p>

<p align="center">
  <img src="MainBoard/plots/9b_dual_norm_pot.svg" width="85%" alt="Simulation 9B - Dual Comparator, Normalled Input A, POT Threshold">
</p>

### 11. Normalled Input Signal – CV Thresholds

Signal B is normalled to Signal A. Both comparator thresholds are controlled by external voltage sources V3 and V2, respectively.

<p align="center">
  <img src="MainBoard/plots/11a_dual_norm_cv.svg" width="85%" alt="Simulation 11A - Dual Comparator, Normalled Input B, CV Threshold">
</p>

<p align="center">
  <img src="MainBoard/plots/11b_dual_norm_cv.svg" width="85%" alt="Simulation 11B - Dual Comparator, Normalled Input A, CV Threshold">
</p>

## Window Comparator Mode

In Window Comparator Mode, the two comparators operate together to detect when an input signal is within or outside the window established by the upper and lower thresholds.

### 3. Normalled Input Signal – POT Thresholds

Signal A is normalled to Signal B. The upper and lower window thresholds are controlled by their respective potentiometers.

<p align="center">
  <img src="MainBoard/plots/3a_wind_norm_pot.svg" width="85%" alt="Simulation 3A - Window Comparator, Normalled Input A, POT Thresholds">
</p>

<p align="center">
  <img src="MainBoard/plots/3b_wind_norm_pot.svg" width="85%" alt="Simulation 3B - Window Comparator, Normalled Input B, POT Thresholds">
</p>

### 4. Denormalled Input Signals – POT Thresholds

Signal A and Signal B operate independently. The upper and lower window thresholds are controlled by their respective potentiometers.

<p align="center">
  <img src="MainBoard/plots/4a_wind_denorm_pot.svg" width="85%" alt="Simulation 4A - Window Comparator, Denormalled Input A, POT Thresholds">
</p>

<p align="center">
  <img src="MainBoard/plots/4b_wind_denorm_pot.svg" width="85%" alt="Simulation 4B - Window Comparator, Denormalled Input B, POT Thresholds">
</p>

### 7. Normalled Input Signal – CV Thresholds

Signal A is normalled to Signal B. The upper and lower window thresholds are supplied by external voltage sources V2 and V3, respectively.

<p align="center">
  <img src="MainBoard/plots/7a_wind_norm_cv.svg" width="85%" alt="Simulation 7A - Window Comparator, Normalled Input A, CV Thresholds">
</p>

<p align="center">
  <img src="MainBoard/plots/7b_wind_norm_cv.svg" width="85%" alt="Simulation 7B - Window Comparator, Normalled Input B, CV Thresholds">
</p>

### 8. Denormalled Input Signals – CV Thresholds

Signal A and Signal B operate independently. The upper and lower window thresholds are supplied by external voltage sources V2 and V3, respectively.

<p align="center">
  <img src="MainBoard/plots/8a_wind_denorm_cv.svg" width="85%" alt="Simulation 8A - Window Comparator, Denormalled Input A, CV Thresholds">
</p>

<p align="center">
  <img src="MainBoard/plots/8b_wind_denorm_cv.svg" width="85%" alt="Simulation 8B - Window Comparator, Denormalled Input B, CV Thresholds">
</p>

### 10. Normalled Input Signal – POT Thresholds

Signal B is normalled to Signal A. The upper and lower window thresholds are controlled by their respective potentiometers.

<p align="center">
  <img src="MainBoard/plots/10a_wind_norm_pot.svg" width="85%" alt="Simulation 10A - Window Comparator, Normalled Input B, POT Thresholds">
</p>

<p align="center">
  <img src="MainBoard/plots/10b_wind_norm_pot.svg" width="85%" alt="Simulation 10B - Window Comparator, Normalled Input A, POT Thresholds">
</p>

### 12. Normalled Input Signal – CV Thresholds

Signal B is normalled to Signal A. The upper and lower window thresholds are supplied by external voltage sources V3 and V2, respectively.

<p align="center">
  <img src="MainBoard/plots/12a_wind_norm_cv.svg" width="85%" alt="Simulation 12A - Window Comparator, Normalled Input B, CV Thresholds">
</p>

<p align="center">
  <img src="MainBoard/plots/12b_wind_norm_cv.svg" width="85%" alt="Simulation 12B - Window Comparator, Normalled Input A, CV Thresholds">
</p>



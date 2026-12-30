# Comparator
Discrete Comparator

## Schematic
![schematic](MainBoard/images/main_schematic.png)
![comparator circuit](MainBoard/images/comparator_schematic.png)
![power supply](MainBoard/images/powersupply_schematic.png)

## Runtime & Build
  - **Ubuntu/Debian**:
    ```bash
    sudo apt install ngspice kicad
    ```
  - **Generate the Netlist**:
    ```
    kicad-cli sch export netlist \
        --format spice \
        -o MainBoard/Comparator.cir \
        MainBoard/MainBoard.kicad_sch
    ```
  - **Run the Simulation**:
    ```
    ngspice MainBoard/Comparator.cir
    ```
# Simulations

The following simulations demonstrate the Dual Comparator and Window Comparator operating modes under different input-normaling and threshold-source configurations.

Each simulation includes plots for Comparator A and Comparator B, showing the input signals, threshold voltages, and corresponding gate outputs.

## Dual Comparator Mode

In Dual Comparator Mode, the two comparators operate independently, each with its own threshold.

### 1. Normalled Input Signal – POT Thresholds

Signal A is normalled to Signal B. Both comparator thresholds are controlled by their respective potentiometers.

![Simulation 1A - Dual Comparator, Normalled Input A, POT Threshold](MainBoard/plots/1a_dual_norm_pot.svg)

![Simulation 1B - Dual Comparator, Normalled Input B, POT Threshold](MainBoard/plots/1b_dual_norm_pot.svg)

### 2. Denormalled Input Signals – POT Thresholds

Signal A and Signal B operate independently. Both comparator thresholds are controlled by their respective potentiometers.

![Simulation 2A - Dual Comparator, Denormalled Input A, POT Threshold](MainBoard/plots/2a_dual_denorm_pot.svg)

![Simulation 2B - Dual Comparator, Denormalled Input B, POT Threshold](MainBoard/plots/2b_dual_denorm_pot.svg)

### 5. Normalled Input Signal – CV Thresholds

Signal A is normalled to Signal B. The upper and lower thresholds are supplied by external voltage sources V5 and V3, respectively.

![Simulation 5A - Dual Comparator, Normalled Input A, CV Threshold](MainBoard/plots/5a_dual_norm_cv.svg)

![Simulation 5B - Dual Comparator, Normalled Input B, CV Threshold](MainBoard/plots/5b_dual_norm_cv.svg)

### 6. Denormalled Input Signals – CV Thresholds

Signal A and Signal B operate independently. The upper and lower thresholds are supplied by external voltage sources V5 and V3, respectively.

![Simulation 6A - Dual Comparator, Denormalled Input A, CV Threshold](MainBoard/plots/6a_dual_denorm_cv.svg)

![Simulation 6B - Dual Comparator, Denormalled Input B, CV Threshold](MainBoard/plots/6b_dual_denorm_cv.svg)


## Window Comparator Mode

In Window Comparator Mode, the two comparators operate together to detect when an input signal is within or outside the window established by the upper and lower thresholds.

### 3. Normalled Input Signal – POT Thresholds

Signal A is normalled to Signal B. The upper and lower window thresholds are controlled by their respective potentiometers.

![Simulation 3A - Window Comparator, Normalled Input A, POT Thresholds](MainBoard/plots/3a_wind_norm_pot.svg)

![Simulation 3B - Window Comparator, Normalled Input B, POT Thresholds](MainBoard/plots/3b_wind_norm_pot.svg)

### 4. Denormalled Input Signals – POT Thresholds

Signal A and Signal B operate independently. The upper and lower window thresholds are controlled by their respective potentiometers.

![Simulation 4A - Window Comparator, Denormalled Input A, POT Thresholds](MainBoard/plots/4a_wind_denorm_pot.svg)

![Simulation 4B - Window Comparator, Denormalled Input B, POT Thresholds](MainBoard/plots/4b_wind_denorm_pot.svg)

### 7. Normalled Input Signal – CV Thresholds

Signal A is normalled to Signal B. The upper and lower window thresholds are supplied by external voltage sources V5 and V3, respectively.

![Simulation 7A - Window Comparator, Normalled Input A, CV Thresholds](MainBoard/plots/7a_wind_norm_cv.svg)

![Simulation 7B - Window Comparator, Normalled Input B, CV Thresholds](MainBoard/plots/7b_wind_norm_cv.svg)

### 8. Denormalled Input Signals – CV Thresholds

Signal A and Signal B operate independently. The upper and lower window thresholds are supplied by external voltage sources V5 and V3, respectively.

![Simulation 8A - Window Comparator, Denormalled Input A, CV Thresholds](MainBoard/plots/8a_wind_denorm_cv.svg)

![Simulation 8B - Window Comparator, Denormalled Input B, CV Thresholds](MainBoard/plots/8b_wind_denorm_cv.svg)

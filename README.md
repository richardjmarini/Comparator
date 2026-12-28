# Comparator
Discrete Comparator

## Schematic
![schematic](MainBoard/images/main_schematic.png)
![comparator circuit](MainBoard/images/coimparator_schematic.png)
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
        -o MainBoard/MainBoard.cir \
        MainBoard/MainBoard.kicad_sch
    ```
  - **Run the Simulation**:
    ```
    ngspice MainBoard/MainBoard.cir
    ```
## Simulation(s)
### Alternating Signal via Inverting Input
![variable upper threshold](MainBoard/images/variable_upper_threshold.png)
![variable lower threshold](MainBoard/images/variable_lower_threshold.png)
### Constant Signal via Inverting Input
![constant upper threshold](MainBoard/images/constant_upper_threshold.png)
![constant lower threshold](MainBoard/images/constant_lower_threshold.png)
### Window Comparator Mode
![constant upper and lower threshold](MainBoard/images/constant_upper_and_lower_threshold_window_comparator.png)
![variable upper threshold](MainBoard/images/variable_upper_threshold_window_comparator.png)

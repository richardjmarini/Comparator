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
        -o MainBoard/MainBoard.cir \
        MainBoard/MainBoard.kicad_sch
    ```
  - **Run the Simulation**:
    ```
    ngspice MainBoard/MainBoard.cir
    ```
## Simulation(s)
### Dual Comparator Mode
![Dual Comparator Mode w/ Normalled Input Signal and Constant Upper and Lower Thresholds](MainBoard/images/dual_comp_norm_sig_const_upper_thres_const_lower_thres.png)
![Dual Comparator Mode w/ Normallled Input Signal and Varring Upper Threshold and Constant Lower Threshold](MainBoard/images/dual_comp_norm_sig_var_upper_thres_const_lower_thres.png)
### Window Comparator Mode
![Window Comparator Mode w/ Normalled Input Signal and Constant Upper and Lower Thresholds](MainBoard/images/win_comp_norm_sig_const_upper_thres_const_lower_thres.png)
![Window Comparator Mode w/ Normalled Input Signal and Varying Upper Threshold and Constant Lower Thresold](MainBoard/images/win_comp_norm_sig_var_upper_thres_const_lower_thres.png)

<picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/microchip_logo_white_red.png">
  <source media="(prefers-color-scheme: light)" srcset="images/microchip_logo_black_red.png">
    <img alt="Microchip Logo." src="images/microchip_logo_black_red.png">
</picture> 

# MATLAB/Simulink Model of Single-Stage Boost Power Factor Correction Demonstration: MCHV-230VAC-1.5kW and dsPIC33AK128MC106 Motor Control DIM

## 1. INTRODUCTION

This document describes the setup requirements for single-stage boost power factor correction algorithm on the hardware platform [EV78U65A](https://www.microchip.com/en-us/development-tool/ev78u65a) "MCHV-230VAC-1.5kW Development Board"  and [EV68M17A](https://www.microchip.com/en-us/development-tool/ev68m17a) "dsPIC33AK128MC106 Motor Control Dual In-line Module (DIM)".

Enhance your embedded applications with Microchip's high-performance [dsPIC® Digital Signal Controllers (DSCs)](https://www.microchip.com/en-us/products/microcontrollers-and-microprocessors/dspic-dscs). Visit our [Motor Control and Drive page](https://www.microchip.com/en-us/solutions/technologies/motor-control-and-drive) to stay updated on the latest motor control solutions from Microchip.
</br>

## 2.	SUGGESTED DEMONSTRATION REQUIREMENTS
### 2.1 MATLAB Model Required for the Demonstration
-  MATLAB model can be cloned or downloaded as zip file from the Github repository ([link](https://github.com/microchip-pic-avr-solutions/matlab-mchv230vac1.5kw-33ak128mc106-pfc)).

### 2.2	Software Tools Used for Testing the MATLAB/Simulink Model
-	MPLAB X IDE and IPE (v6.25)
-	XC16 compiler (v3.30)
- Device Family Pack (DFP): **dsPIC33AK-MC_DFP v1.2.125**
- Curiosity/Starter Kits Tool Pack : **PKOB4_TP v1.19.1503**
-	MATLAB R2025b
-	Required MATLAB add-on packages
    -	Simulink (v25.2)
    -	Simulink Coder (v25.2)
    -	Stateflow (v25.2)
    -	MATLAB Coder (v25.2)
    -	Embedded Coder (v25.2)
    -	MPLAB Device blocks for Simulink (v3.63.03)
    - Motor Control Blockset (v25.2)

> **_NOTE:_**
>The software used for testing the model during release is listed above. It is recommended to use the version listed above or later versions for building the model.

### 2.3	Hardware Tools Required for the Demonstration
- MCHV-230VAC-1.5kW Development Board ([EV78U65A](https://www.microchip.com/en-us/development-tool/ev78u65a))
- dsPIC33AK128MC106 Motor Control Dual In-line Module ([EV68M17A](https://www.microchip.com/en-us/development-tool/ev68m17a))
- AC Source for powering the Development Board: 150-230V<sub>ac rms</sub> , 50Hz
- Bulb load

> **_NOTE:_**
> Items [EV78U65A](https://www.microchip.com/en-us/development-tool/ev78u65a), and [EV68M17A](https://www.microchip.com/en-us/development-tool/ev68m17a) are available to purchase directly from [microchip DIRECT](https://www.microchipdirect.com/)

## 3. HARDWARE SETUP
This section describes the hardware setup required for the demonstration.
Refer ["Motor Control High Voltage 230VAC-1.5kW Development Board User's Guide"](https://ww1.microchip.com/downloads/aemDocuments/documents/MCU16/ProductDocuments/UserGuides/Motor-Control-High-Voltage-230VAC-1.5kW-Dev-Board-Users-Guide-DS70005576.pdf), before operating the unit.

> **Note:** </br>
>In this document, hereinafter the MCHV-230VAC-1.5kW Development Board is referred as **development board**.

1. Ensure the development board is not powered and it is fully discharged. Verify the LEDs **LD1**(Green) and **LD4**(Red) on Power Factor Correction Board and **LD1**(Green) on Motor Control Inverter Board are not glowing. 

     <p align="left" >
     <img  src="images/MCHVnotpowered.jpg" width="500"></p>

2. Remove the thumb screw and open the top cover of the enclosure and measure the DC Bus voltage across the terminals which reads approximately '0 VDC'. If the voltage is greater than 1V, wait until it is completely discharged.

3. Connect the positive terminal of the bulb load to connector J3 and the negative terminal to connector J8 provided on the development Board.</p>

     <p align="left" >
     <img src="images/loadConnection.PNG" width="500"></p>


4. Insert the **dsPIC33AK128MC106 Motor Control DIM** into the DIM Interface **connector J2** on the development board. Make sure the DIM is placed correctly and oriented before going ahead. Close the top cover of the enclosure and secure it with the thumb screw.

     <p align="left" >
     <img  src="images/dimconnected.PNG" width="500"/></p>

5. Power the PFC board using a controlled AC source by applying a voltage within in the range 150-230V<sub>ac rms</sub> and a frequency of 50Hz through IEC connector **connector J1** provided on the PFC board.

      <p align="left">
      <img  src="images/mchvPower.JPG" width="500"/></p>

> **Note:** </br>
>The Development Board is designed to operate in the 90 to 230V<sub>ac rms</sub> voltage range with a maximum input current of 10A<sub>rms</sub>. In the Input AC voltage range of 90 to 150V<sub>ac rms</sub>, the maximum input power to the Development Board must be derated (<1500W) to maintain the input current through the socket to less than or equal to 10A<sub>rms</sub>.

6. The Development Board has an on-board programming tool called the Isolated PKoB4 Daughter Board. To use the on-board programmer, connect a micro-USB cable between the Host PC and connector J11(**PROGRAM**) on the development board.
      <p align="left">
      <img  src="images/mchvProgrammer.JPG" width="500"/></p>
> **Note:** </br>
> Use only **shielded micro-USB** cables intended for data transfer.

 7. To establish serial communication with the host PC, connect a micro-USB cable between the host PC and connector J8(**USB-UART**) on the development board. 
      <p align="left">
      <img  src="images/usbUart.JPG" width="500"/></p>
 
 </br>
 
## 4.	BASIC DEMONSTRATION
<p style='text-align: justify;'> Follow the below instructions step-by-step, to set up and run the motor control demo application:</p>

1. Launch MATLAB (refer the section ["2.2 Software Tools Used for Testing the MATLAB/Simulink Model"](#22-software-tools-used-for-testing-the-matlabsimulink-model)). </p> 

2. Open the folder downloaded from the repository, in which MATLAB files are saved (refer the section ["2.1 MATLAB Model Required for the Demonstration"](#21-matlab-model-required-for-the-demonstration)).
    <p align="left" >
    <img  src="images/dem1.png"width="500"></p>

3.	<p style='text-align: justify;'> Double click and open the MATLAB script file (.m file). This script file contains the configuration parameters for single-stage boost power factor correction converter. By default, the script is configured to calculate control parameters at a PWM frequency of 64 kHz, as the Power Factor Correction (PFC) board is specifically designed to operate at this switching frequency.Run the file by clicking the <b>“Run”</b> icon and wait till all variables gets loaded on the <b>‘Workspace’</b> tab.
    
    <p align="left">
      <img  src="images/dem2.png"width="500"></p>
    </p>

4.	Double click on the PFC Simulation Simulink model - <b>pfc_simulation.slx</b>.
    
    <p align="left">
      <img  src="images/dem3.png"width="500"></p>
    </p>

5.	<p style='text-align: justify;'>This opens the Simulink model as shown below. Click on the <b>"Run"</b> icon to start the simulation.
    
    <p align="left">
      <img  src="images/dem5.png"width="500"></p>
    </p>

6.	<p style='text-align: justify;'>To plot the simulation result, <b>Data Inspector</b> is used (refer to figure below). To observe the additional signals, log them as required. Alternatively, normal Simulink Scope can be used to plot the signals.
    
    <p align="left">
      <img  src="images/dem6.png"width="500"></p>
    </p>
7.	Double click on the PFC code generation simulink model - <b>pfc_codegen.slx</b>.
    
    <p align="left">
      <img  src="images/codegen_mdl_select.png"width="500"></p>
    </p>

8.	<p style='text-align: justify;'>This opens the simulink model as shown below. 
    
    <p align="left">
      <img  src="images/codegen_mdl.png"width="500"></p>
    </p>
9.	<p style='text-align: justify;'>From this Simulink model an MPLAB X project can be generated. <p style='text-align: justify;'>To generate the code from the Simulink model, go to the <b>"MICROCHIP"</b> tab, and enable the tabs shown in the figure below. 
    
    <p align="left">
      <img  src="images/dem7.png"width="500"></p>
    </p>

10.	<p style='text-align: justify;'>	To generate the code, click on <b>"Build" </b> option under the <b>“Microchip”</b> tab and <b>"Build, Deploy & Start" </b> drop down. This will generate the MPLAB X project from the Simulink model and program the dsPIC33AK128MC106 device.
    
    <p align="left">
      <img  src="images/demo8.png"width="500"></p>
    </p>

11.	<p style='text-align: justify;'>After completing the process, the <b>‘Operation Succeeded’</b> message will be displayed on the <b>‘Diagnostics Viewer’</b>.
    
    <p align="left">
      <img  src="images/dem9.png"width="500"></p>
    </p>

12.	If the device is successfully programmed,**LED1(D15)** will be **blinking**, indicating that the dsPIC® DSC is enabled.
    <p align="left">
     <img  src="images/led.png" width="500"></p>

13. Measure the DC Bus voltage across the terminals (**VDC** and **PGND**) and ensure that the voltage is approximately 380V.
    <p align="left">
     <img  src="images/VDC_measure.png" width="500"/></p>
    
## 5. DATA VISUALIZATION USING MOTOR CONTROL BLOCKSET (MCB) HOST MODEL
<p style='text-align: justify;'>The model comes with the initialization required for data visualization using Motor Control Blockset Host Model (MCB Host Model). The MCB Host Model is a Simulink model which facilitates data visualization through the UART Serial Interface.

1. <p style='text-align: justify;'>To establish serial communication with the host PC, connect a micro-USB cable between the host PC and connector J16 on the development board. This interface is also used for programming.

2. <p style='text-align: justify;'>Enter the COM port number of the USB connection in the MATLAB script file.
    <p align="left">
      <img  src="images/host1.png"width="500"></p>
    </p>
3. Ensure the simulink model is programmed and running as described under section ["4. Basic Demonstration"](#4-basic-demonstration) by following steps 1 through 13.
4. Open the **mcb_hostmodel_dsPIC33A.slx** model and click on the **Run** icon to plot the real time data.
    <p align="left">
      <img  src="images/host_2.png"width="500"></p>
    </p>
5. Select the signals on **Debug Select Value** pannel to plotted available signals on the scope.
    <p align="left">
      <img  src="images/host_3.png"width="500"></p>
    </p>

## 	REFERENCES:
For more information, refer to the following documents or links.
1. AN1106 Application Note “[Power Factor Correction in Power Conversion Applications
Using the dsPIC® DSC](https://ww1.microchip.com/downloads/en/Appnotes/01106A.pdf)”
2. Motor Control High Voltage 230VAC-1.5kW Development Board User’s Guide ([DS70005576](https://ww1.microchip.com/downloads/aemDocuments/documents/MCU16/ProductDocuments/UserGuides/Motor-Control-High-Voltage-230VAC-1.5kW-Dev-Board-Users-Guide-DS70005576.pdf))
3. dsPIC33AK128MC106 Motor Control Dual In-Line Module (DIM) Information Sheet ([DS70005527](https://ww1.microchip.com/downloads/aemDocuments/documents/MCU16/ProductDocuments/InformationSheet/dsPIC33AK128MC106-Motor-Control-Dual-In-Line-Module-DIM-Information-Sheet-DS70005527.pdf))
4. dsPIC33AK128MC106 Family datasheet ([DS70005539](https://ww1.microchip.com/downloads/aemDocuments/documents/MCU16/ProductDocuments/DataSheets/dsPIC33AK128MC106-Family-Data-Sheet-DS70005539.pdf))
5. MPLAB® X IDE User’s Guide ([DS50002027](https://ww1.microchip.com/downloads/en/DeviceDoc/50002027E.pdf) or [MPLAB® X IDE help](https://microchipdeveloper.com/xwiki/bin/view/software-tools/x/))
6. [MPLAB® X IDE installation](http://microchipdeveloper.com/mplabx:installation)
7. [MPLAB® XC-DSC Compiler installation](https://developerhelp.microchip.com/xwiki/bin/view/software-tools/xc-dsc/install/)
8.  [Motor Control Blockset](https://in.mathworks.com/help/mcb/)
9.  [MPLAB Device Blocks for Simulink :dsPIC, PIC32 and SAM mcu](https://in.mathworks.com/matlabcentral/fileexchange/71892-mplab-device-blocks-for-simulink-dspic-pic32-and-sam-mcu)
 
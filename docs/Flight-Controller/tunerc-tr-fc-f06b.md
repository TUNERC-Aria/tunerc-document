# EZ3 Document

## Hardware Versions
The EZ3 currently has two hardware iterations. You can identify the specific version by checking the silk-screen printing (marking) on the flight controller. The differences are as follows:
#### Silk-screen: **F06B-25W35**  
Description: This version features smaller motor solder pads.  
Note: This is a pre-production/limited version; general users will typically not receive this unit.
#### Silk-screen: **F06B-25W46**  
Description: This is the first official retail version.  
Key Components List:  
  
1. FC-MCU: AT32F435CGU7
2. FC-IMU: ICM-42688-P
3. FC-BARO: DPS310XTSA1
4. ESC-MCU: EFM8BB51F16G-C-QFN20
5. RX-MCU: ESP32-C3FH4
6. RX-RFIC: SX1280IMLTRT  
#### Silk-screen: **F06B-26W45**
This version is designated as V1.2, with SKU TR-FC-F06B-2645
Following are the new changes and features we've made with this EZ3 V1.2 AIO.

- Higher performance LDO is used for further reducing noise.  
- OSD interface is updated from soldering pads to a connector. You can now plug in the OSD module directly to the EZ3 AIO, no soldering is needed.  
- TX4 soldering pad is now featured on the board; When you use analog vtx, you can set the TX4 port as SmartAudio.  
- The power supply path for the ESC MCU is also updated, which means that you don't need to plug in the battery when you update the ESC firmware or do any ESC settings.  

Adjusted select key components. Below is the list of updated key components:  

1. FC-MCU: AT32F435CGU7
2. FC-IMU: **BMI270**
3. FC-BARO: **DPS368XTSA1**
4. ESC-MCU: EFM8BB51F16G-C-QFN20
5. RX-MCU: ESP32-C3FH4
6. RX-RFIC: SX1280IMLTRT
  
## 3D Models
We provide 3D design files for the EZ3, which users can utilize for custom frame design or generating high-quality renders.  
Please click the link below to download the 3D files:  
[Download 3D Files](https://github.com/TUNERC-Aria/tunerc-document/blob/main/docs/Flight-Controller/tr-fc-f06b/_FC-F06B.zip)

The file is provided as a .zip archive, which contains a .step file (Format: STEP AP214).

The 3D model includes 4 motor connectors and 4 damping balls. Please note that the motor connectors are not included in the flight controller package. The damping balls are the specific ones recommended by TUNERC and can be found in the flight controller's accessory bag; users will need to install them manually.  

## Test Point Information
The image below provides detailed information for all test points on the EZ3.  
![BOT](../../Flight-Controller/tr-fc-f06b/F06B-25W46-B.svg)  
![TOP](../../Flight-Controller/tr-fc-f06b/F06B-25W46-T.svg)

## Power supply schematic
The following images show the power supply structure of the EZ3.  
![11](../../Flight-Controller/tr-fc-f06b/Power_supply_schematic.png)

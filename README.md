# NXP Application Code Hub
[<img src="https://mcuxpresso.nxp.com/static/icon/nxp-logo-color.svg" width="100"/>](https://www.nxp.com)

## Control LED Brightness with eMIOS PWM using ADC and UART messaging
This application demos how control the brightness of an LED by using the eMIOS PWM, ADC and UART peripherals with MCAL/RTD drivers on the S32K358 microcontroller using S32 Design Studio. The application runs in two modes that are toggled with the SW2 push button: FADE mode and POT mode.

[<p align="center"><img src="images/FRDM_A_S32K358_eMIOS_PWM_ADC_UART.png" width="500"/></p>](./images/FRDM_A_S32K358_eMIOS_PWM_ADC_UART.png)

#### Boards: FRDM-A-S32K358
#### Categories: Analog Front End, Low Power
#### Peripherals: eMIOS, ADC, UART
#### Toolchains: S32 Design Studio IDE

## Table of Contents
1. [Software and Tools](#step1)
2. [Hardware](#step2)
3. [Setup](#step3)
4. [Results](#step4)
5. [Support](#step5)
6. [Release Notes](#step6)

## 1. Software and Tools<a name="step1"></a>
This example was developed using the FRDM Automotive Bundle for S32K3 + S32M27. To download and install the complete software and tools ecosystem, use the following link:
- [ FRDM Automotive S32K3 + S32M27 Board Installation Package](https://www.nxp.com/app-autopackagemgr/automotive-software-package-manager:AUTO-SW-PACKAGE-MANAGER?currentTab=0&selectedDevices=S32K3&applicationVersionID=203)

## 2. Hardware<a name="step2"></a>
### 2.1 Required Hardware
- Personal Computer
- Type-C USB cable
- [FRDM-A-S32K358](https://www.nxp.com/design/design-center/development-boards-and-designs/FRDM-A-S32K358)
[<p align="center"><img src="https://www.nxp.com/assets/images/en/chip-images/FRDM-A-S32K358-TOP.jpg" width="500"/></p>](https://www.nxp.com/assets/images/en/chip-images/FRDM-A-S32K358-TOP.jpg)

### 2.2 Debugger Connection
- Connect the Type-C USB cable to PC and FRDM-A-S32K358 board for power supply and debugging

### 2.3 Signal Connections
| Signal        | MCU Resource                         | Description                                              |
|---------------|--------------------------------------|----------------------------------------------------------|
| LED2_GREEN    | eMIOS_2 channel 22 (EMIOS_2_CH_22)   | PWM output controlling the on-board green LED brightness |
| ADC_POT0      | ADC2, physical channel 43            | Potentiometer wiper (S19_ChanNum43 / Adc_Pot0)           |
| SW2           | PTH1 / GPIO 225 (input, active-high) | Push button used to toggle between FADE and POT modes    |
| UART          | LPUART instance 0, 115200 8N1        | Serial console for status/telemetry output               |

All pins are configured through the Pin Manager (MEX) and set up by the Port driver at startup.

## 3. Setup<a name="step3"></a>

### 3.1 Import the Project into S32 Design Studio IDE
1. Open S32 Design Studio IDE, in the Dashboard Panel, choose **Import project from Application Code Hub**.
   [<p align="center"><img src="images/import_project_1.png" width="400"/></p>](./images/import_project_1.png)

2. Find the demo by searching: [dm-control-led-emios-pwm-adc-uart-s32k358](https://mcuxpresso.nxp.com/appcodehub?search=dm-control-led-emios-pwm-adc-uart-s32k358)
3. Open the project, click the **GitHub link**, S32 Design Studio IDE will automatically retrieve project attributes, then click **Next>**.
    [<p align="center"><img src="images/import_project_3.png" width="600"/></p>](./images/import_project_3.png)

4. Select **main** branch and then click **Next>**.

5. Select your local path for the repo in **Destination->Directory:** window. The S32 Design Studio IDE will clone the repo into this path, click **Next>**.

6. Select **Import existing Eclipse projects** then click **Next>**.

7. Select the project in this repo (only one project in this repo) then click **Finish**.

### 3.2 Generating, Building and Running the Example
1. In Project Explorer, right-click the project and select **Update Code and Build Project**. This will generate the configuration (Pins, Clocks, Peripherals), update the source code and build the project using the active configuration (e.g. Debug_FLASH).
Make sure the build completes successfully and the *.elf file is generated without errors.
[<p align="center"><img src="images/update_and_build.png" width="200"/></p>](./images/update_and_build.png)
Press **Yes** in the **SDK Component Management** pop-up window to continue.

2. Go to **Debug** and select **Debug Configurations**. There will be a debug configuration for this project:
[<p align="center"><img src="images/Debug_config.png" width="200"/></p>](./images/Debug_config.png)

        Configuration Name                  Description
        -------------------------------     -----------------------
        $(example)_debug_flash_pemicro      Debug the FLASH configuration using PEmicro probe

    Select the desired debug configuration and click on **Debug**. Now the perspective will change to the **Debug Perspective**.
    Use the controls to control the program flow.

## 4. Results<a name="step4"></a>
- **FADE mode (default):** LED2_GREEN performs a continuous fade-in / fade-out (breathing) pattern by ramping the eMIOS PWM duty cycle. The current duty cycle is periodically reported over UART.
- **POT mode:** the potentiometer wiper is sampled on ADC2 (channel 43 / ADC_POT0) using an interrupt-driven, software-triggered one-shot conversion (the Group0 end-of-conversion notification signals completion), filtered with an Exponential Moving Average (EMA) low-pass filter, and mapped to the eMIOS PWM duty cycle so that turning the potentiometer changes the LED brightness. The raw/filtered ADC value and resulting duty cycle are reported over UART (only when the value changes).

[<p align="center"><img src="images/FRDM_A_S32K358_eMIOS_PWM_ADC_UART_Result.gif"/></p>](./images/FRDM_A_S32K358_eMIOS_PWM_ADC_UART_Result.gif)

Pressing **SW2** (PTH1 / GPIO 225, active-high) switches between FADE and POT modes.
Open a serial terminal on the enumerated COM port (settings: 115200 baud, 8 data bits, no parity, 1 stop bit, no flow control).

At startup a banner is printed and the application enters **FADE mode**:

```
Ready: SW2 toggles POT/FADE mode
[FADE] up    duty=  0%
[FADE] up    duty= 12%
[FADE] up    duty= 25%
...
[FADE] down  duty= 75%
[FADE] down  duty= 50%
...
```

The green LED (LED2_GREEN) breathes in and out while the current PWM duty cycle is reported over UART (throttled, integer percent only).

Press **SW2** to switch to **POT mode**:

```
[MODE] -> POT
[POT]  raw= 8192 filt= 8190  duty= 50%
[POT]  raw=12300 filt=12250  duty= 74%
```

In POT mode the potentiometer wiper is sampled on ADC2 (channel 43), filtered with an EMA low-pass filter, and mapped to the PWM duty cycle. A new line is printed only when the integer duty percent changes, so a steady potentiometer produces no repeated output. Press **SW2** again to return to FADE mode (`[MODE] -> FADE`).

The ADC is calibrated at startup (`Adc_Calibrate`) before the potentiometer group notification is enabled, which is required for accurate readings.

## 5. Support<a name="step5"></a>
For general technical questions related to NXP microcontrollers, please use the *NXP Community Forum*.
#### Project Metadata

<!----- Boards ----->
[![Board badge](https://img.shields.io/badge/Board-FRDM&ndash;A&ndash;S32K358-blue)](https://mcuxpresso.nxp.com/appcodehub?hwBoard=FRDM-A-S32K358)

<!----- Categories ----->
[![Category badge](https://img.shields.io/badge/Category-ANALOG%20FRONT%20END-yellowgreen)](https://mcuxpresso.nxp.com/appcodehub?category=analog_front_end)
[![Category badge](https://img.shields.io/badge/Category-LOW%20POWER-yellowgreen)](https://mcuxpresso.nxp.com/appcodehub?category=low_power)

<!----- Peripherals ----->
[![Peripheral badge](https://img.shields.io/badge/Peripheral-EMIOS-yellow)](https://mcuxpresso.nxp.com/appcodehub?peripheral=emios)
[![Peripheral badge](https://img.shields.io/badge/Peripheral-ADC-yellow)](https://mcuxpresso.nxp.com/appcodehub?peripheral=adc)
[![Peripheral badge](https://img.shields.io/badge/Peripheral-UART-yellow)](https://mcuxpresso.nxp.com/appcodehub?peripheral=uart)

<!----- Toolchains ----->
[![Toolchain badge](https://img.shields.io/badge/Toolchain-S32%20Design%20Studio%20IDE-orange)](https://mcuxpresso.nxp.com/appcodehub?toolchain=s32_design_studio_ide)

Questions regarding the content/correctness of this example can be entered as Issues within this GitHub repository.

>**Note**: For more general technical questions regarding NXP Microcontrollers and the difference in expected functionality, enter your questions on the [NXP Community Forum](https://community.nxp.com/)

[![Follow us on Youtube](https://img.shields.io/badge/Youtube-Follow%20us%20on%20Youtube-red.svg)](https://www.youtube.com/NXP_Semiconductors)
[![Follow us on LinkedIn](https://img.shields.io/badge/LinkedIn-Follow%20us%20on%20LinkedIn-blue.svg)](https://www.linkedin.com/company/nxp-semiconductors)
[![Follow us on Facebook](https://img.shields.io/badge/Facebook-Follow%20us%20on%20Facebook-blue.svg)](https://www.facebook.com/nxpsemi/)
[![Follow us on Twitter](https://img.shields.io/badge/X-Follow%20us%20on%20X-black.svg)](https://x.com/NXP)

## 6. Release Notes<a name="step6"></a>
| Version | Description / Update                                  | Date                         |
|:-------:|-------------------------------------------------------|-----------------------------:|
| 1.0     | Initial release on Application Code Hub               | August 11<sup>th</sup> 2026  |
| 1.1     | Updated to FRDM Automotive S32K3 + S32M27 (RTD 7.0.1) | August 27<sup>th</sup> 2026  |

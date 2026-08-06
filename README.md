![Logo](assets/images/banner.svg)

# ESPHome Smart Dimmer (1x4) V2
ESPHome smart dimmers transform traditional USB light strips into Home Assistant smart lights. This repository includes the custom PCB design, a 3D-printable enclosure, and the ESPHome YAML configuration file.

<!-- ![App Screenshot](assets/images/Screenshot_1.png) -->

<!-- ## Demo -->

## To Get Started

### Hardware
To build this project, you will need the following components:

| Reference | Value | Qty | Footprint |
|-----------|-------|-----|-----------|
| C1 | 1000n | 1 | Capacitor_SMD:C_1206_3216Metric |
| C5,C6,C7,C8,C9,C10,C11,C12,C13,C14 | 22µ | 10 | Capacitor_SMD:C_1206_3216Metric |
| C101,C102,C103,C104,C105 | 10u | 5 | Capacitor_SMD:C_1206_3216Metric |
| C111,C112,C113,C114,C115 | 100n | 5 | Capacitor_SMD:C_1206_3216Metric |
| J1,J2 | USB_A_Stacked | 2 | Connector_USB:USB3_A_Molex_48406-0001_Horizontal_Stacked |
| J3 | USB_C_Receptacle_PowerOnly_6P | 1 | Connector_USB:USB_C_Receptacle_GCT_USB4125-xx-x_6P_TopMnt_Horizontal |
| L1,L2,L3,L4,L5 | 4.7µ | 5 | Inductor_SMD:L_1206_3216Metric |
| Q1,Q2,Q3,Q4 | IRLB8721PBF | 4 | Package_TO_SOT_THT:TO-220-3_Vertical |
| R1,R2,R3,R4 | 100 | 4 | Resistor_SMD:R_1206_3216Metric |
| R101,R104,R106,R108,R110 | 49.9K | 5 | Resistor_SMD:R_1206_3216Metric |
| R102,R103,R105,R107,R109 | 9.53k | 5 | Resistor_SMD:R_1206_3216Metric |
| R301,R302 | 4.7K | 2 | Resistor_SMD:R_1206_3216Metric |
| U2 | HUSB238_xxxDD | 1 | Package_DFN_QFN:WDFN-10-1EP_3x3mm_P0.5mm_EP1.8x2.5mm |

* **Microcontroller:** ESP32-C3
* **N-Channel MOSFET * 4:** IRLB8721PBF
* **5V Buck Converter * 5:** MP1584EN-style module designed for a 17.5mm × 12mm footprint. It supports a 5V–20V DC input and delivers a fixed 5V output up to 1.8A (9W per USB-A port). These will be directly surface-mounted (SMT). ([Amazon Reference](https://www.amazon.com/Voltage-Regulator-Reducer-Converter-MP1584EN/dp/B0D7VJF9RX)).

* **PCB:** Available in the [`hardware/pcb`](hardware/pcb) directory. Compatible with any standard PCB fabrication service.

<!--- * **3D Enclosure (Optional):** Available in the [`hardware/3d model`](hardware/3d%20model) directory. It requires 2x M3 8mm screws to secure the PCB to the case.(Not the best design but it work!) -->

> **Note:** This design required surface-mount and thru-hole soldering!

### Software
1. Download or copy the configuration file located at [`firmware/esphome/dimmer-1x4.yaml`](firmware/esphome/dimmer-1x4.yaml) into your ESPHome environment.
2. Flash the firmware onto your ESP32-C3.
3. Add the newly discovered device via the Home Assistant integrations page.
4. ???
5. 

## Roadmap
- 3D-printed enclosure
- Integrated DC-DC conversion


## FAQ
- #### Did you use AI?
Yes, I used Google Gemini to fix my grammar and layout of this README.md file.

- #### Why V2?
Learn more about the original design in the archived [V1 repo](https://github.com/Ri0Li/ESPHome-Smart-Dimmer-1x4).


## Feedback
If you have any feedback, please reach out to me at **Work@rioli.net**

## Related
V1: [ESPHome Smart Dimmer 1x4](https://github.com/Ri0Li/ESPHome-Smart-Dimmer-1x4)

Same project but 1 in & out: [ESPHome Smart Dimmer 1x1](https://github.com/Ri0Li/ESPHome-Smart-Dimmer-1x1)

## Acknowledgements
 - [Readme.so Github](https://github.com/octokatherine/readme.so)
 - [ESPHome Github](https://github.com/esphome/esphome)
 - [ESPHome husb238 PR](https://github.com/esphome/esphome/pull/6693)
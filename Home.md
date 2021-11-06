## Table of contents
[General Overview](#General-Overview)  
[Function Overview](#Function-Overview) 
[Connections](#Connections)  
[Measured Performance](#Measured-Performance)  
[Maximum Ratings](#Maximum-Ratings)  
[Parts list](#Parts-list)  
[Assembly Instructions](#Assembly-Instructions)  

# General Overview
This TR-Switch (Transmit/Receive-Switch) is intended to be used in low-field MRI applications. The design is based on a version that has been published with the original [tabletopMRI design](https://tabletop.martinos.org/index.php/Hardware:RF). It has a tx-connector, a rx-connector and a coil-connector. The tx-connector is usually connected to a power amplifier which amplifies the signal that is coming from the MRI console. The rx-connector is usually connected to the receive port of the MRI console, in some cases with a filter and additional low noise amplifier. The coil-connector is usually connected to the (body) coil of the MR tomograph. TR-switch can be operated in two modes, that are controlled via the tx-gate pin. In receive mode tx-mode it connects the tx-port to the coil-port. This mode should be active when HF pulses are being sent. The rx-mode the coil-port is connected to the rx-port. Between the coil- and rx-port are two low-noise amplifiers. The rx-mode should be active after a HF pulse, when the spin echos are received.
![image0](https://raw.githubusercontent.com/menkueclab/TR-switch/master/TRSW%20v1.2%20assembled.jpg)



# Function Overview
TODO

# Connections and Jumpers
TODO

# Measured Performance
| Parameter | Value  |         
| :------------- |:-------------|
| tx to rx switch time | 60 microseconds |
| coil to rx gain | 48.8 dB |
| tx to rx isolation | -41.5 dB |
| noise figure | 2.84 dB |
| 1dB compression coil input | -36.5 dBm |
| coil to rx insertion loss | -0.3 dBm |

## coil to rx gain measurement
![image2](https://raw.githubusercontent.com/menkueclab/TR-switch/master/measurements/v1.2%20S21%20coil-rx%20rx-mode%20double%20pha13.png)
## 1dB compression point measurement
![image3](https://raw.githubusercontent.com/menkueclab/TR-switch/master/measurements/v1.2%20S21%20coil-rx%20rx-mode%20double%20pha13%201dB%20comp.png)
tx to rx switch time measurement
![image4](https://raw.githubusercontent.com/menkueclab/TR-switch/master/measurements/v1.1%20tx%20to%20rx%20transition.jpg)
## noise figure measurement
The noise figure has been calculated as johnson noise + gain - "measured noise" = -174 dBm/Hz + 48.8 dB + 122.36 dBm/Hz
![image5](https://raw.githubusercontent.com/menkueclab/TR-switch/master/measurements/v1.2%20noise%20floor%20rx-mode%20double%20pha13%20input%20open.png)
noise floor of the instrument
![image6](https://raw.githubusercontent.com/menkueclab/TR-switch/master/measurements/ZNL%20noise%20floor%20input%20open.png)
## tx to rx isolation measurement
![image1](https://raw.githubusercontent.com/menkueclab/TR-switch/master/measurements/v1.2%20S21%20tx-rx%20tx-mode.png)


# Maximum ratings
| value | minimum | maximum |
| ------------- |:-------------| :-------------|
| supply voltage | 13 V | 20 V |
| tx-gate high | 3.3 V | 5 V |
| current consumption | - | 0.5 A |

# Parts list
| quantity | part type | manufacturer part name | mouser part id |
| ------------- |:-------------| :-------------| :-------------|
| 1 | OPAmp| OPA551UA/2K5 | 595-OPA551UA/2K5 |
| 1 | LDO 12V | L7812ABV-DG | 511-L7812ABV-DG |
| 1 | LDO var. | LM317T | 511-LM317T |
| 1 | LDO var. | LM337T/NOPB | 926-LM337T/NOPB |
| 1 | Diode | BAT54GWX | 841-BAT54GWX |
| 2 | Diode | BAV99 | 583-BAV99 |
| 2 | PIN Diode (*) | MA4P7001F-1072T | 937-MA4P7001F-1072-T |
| 2 | Reference Diode 2.5V | LM4040C25FTA | 522-LM4040C25FTA |
| 2 | Capacitor 0204 0.47uF | C0510X5R1A474M030BC | 810-C0510X5R1A474MAC |
| 2 | Capacitor 0402 1.5pF | GRM1555C1H1R5WA01D | 81-GRM1555C1H1R5WA1D |
| 2 | Inductor 15uH | LQH32DN150K53L | 81-LQH32DN150K53L |
| 2 | Inductor 2.2uH | 744766902 | 710-744766902 |
| 2 | Inductor 5.1nH | 0603CS-5N1XJLU| 994-0603CS-5N1XJLU |
| 3 | SMA Connector | 1-1478979-0 | 571-1-1478979-0 |
| 3 | Heatsink | ATS-PCB1001 | 984-ATS-PCB1001 |
| 1m | Enameled copper wire 1mm diameter| x | x |

[BOM File with mouser links](https://github.com/menkueclab/TR-Switch/blob/master/parts/TR-Switch.csv)
[Example Mouser cart](https://github.com/menkueclab/TR-Switch/blob/master/parts/Warenkorb_Nov06_0358.xls)

(*) For frequencies lower than 10 MHz, a PIN diode with a longer carrier lifetime should be used, ie [MA4P4001F-1091T](https://www.mouser.de/ProductDetail/MACOM/MA4P4001F-1091T?qs=%2Fha2pyFaduiZMApmfg1D7YUCDttoFGSlORtrocvIb%252Bp%252BKGUvCom7tQ%3D%3D)


# Assembly Instructions
TODO
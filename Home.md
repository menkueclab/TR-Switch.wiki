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

# Connections

# Measured Performance
![image1](https://raw.githubusercontent.com/menkueclab/TR-switch/master/measurements/v1.2%20S21%20tx-coil%20tx-mode.png)
![image2](https://raw.githubusercontent.com/menkueclab/TR-switch/master/measurements/v1.2%20S21%20coil-rx%20rx-mode%20double%20pha13.png)
![image3](https://raw.githubusercontent.com/menkueclab/TR-switch/master/measurements/v1.2%20S21%20coil-rx%20rx-mode%20double%20pha13%201dB%20comp.png)
![image4](https://raw.githubusercontent.com/menkueclab/TR-switch/master/measurements/v1.1%20tx%20to%20rx%20transition.jpg)
![image5](https://raw.githubusercontent.com/menkueclab/TR-switch/master/measurements/v1.2%20noise%20floor%20rx-mode%20double%20pha13%20input%20open.png)
![image6](https://raw.githubusercontent.com/menkueclab/TR-switch/master/ZNL%20noise%20floor%20input%20open.png)

# Maximum ratings

# Parts list

# Assembly Instructions
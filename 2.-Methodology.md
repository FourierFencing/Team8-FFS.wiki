Block Diagram - Overall Design Description

The system we have built is composed of:
A transmitter and a receiver, both of which come in the form of Printed Circuit Boards (PCBs), 
A Raspberry Pi (RPi) with a bluetooth and wifi module,
A phone that supports Android OS and can pair with two devices via bluetooth


As can be seen in the block diagram, the phone is paired with the two individual fencing systems. An original application designed and created by the team is used to obtain and display necessary information from the RPi required to monitor the fencing bout. The transmitter generates two AC signals with frequencies between 10kHz and 17.6kHz which are connected to each fencer’s weapon and lame.  The receiver captures an AC signal, the frequency composition of which indicates the event of the fencing match. The ADC converter used (MCP3008) converts the value to an SPI word which is then sent to the RPi for further processing. A bandgap Butterworth IIR filter is used to filter out undesired frequencies. The system then uses the FFT function to obtain the frequency spectrum of the input signal. The RPi can then determine what is going in the fight; 

An input of 0 Hz indicates an off-target hit, an input of F Weapon indicates that there has been no hit
An input of F Weapon indicates that there has been no hit
An mixed frequency input of F Weapon and F Lame indicates an on-target hit.

If there has been a hit, the RPi captures a timestamp with ms precision from the Epoch clock available from the wifi internet connection and sends the value on the phone monitoring the fight. This timestamp is required because after a hit has been made, there is a specific lockdown period during which a hit made by the other fencer can affect the outcome of the round. More details on each sub-system of the design will be provided later on.

Hardware

As described earlier, the hardware is split into two parts, the transmitter and the receiver. A PCB was made for each of the two subsystems, however the receiver PCB, a design focusing on low power consumption and small overall size (ADC used ADS7883) was replaced by a breadboard that utilized the MCP3008 in the benefit of simple and convenient testing. 

Transmitter

The transmitter PCB is composed of:
4 x VCOs (LTC6906)
2 x Multiplexers (CD4051)
3 x Resistors 8.2 kOhm
3 x Resistors 12 kOhm
3 x Resistors 15 kOhm
3 x Resistors 10 kOhm
12 x Capacitors 1nF
3 x PCB Terminals
3 x 100nF Capacitors
1 x 470nF Capacitor
1 x 5V Voltage Regulator (Optional component, L78M24) 

The transmitter PCB uses 4 VCOs (LTC6906) to generate 4 square waves with the following frequencies:
F1 (Weapon 1) - 10kHz
F2 (Weapon 2) - 12kHz
F3 (Lame 1) - 14.8kHz
F4 (Lame 2) - 17.6kHz

The reason of the two available frequencies for each piece of kit is that the two fencers need to have different frequencies along their kit. The four square waves are manipulated shape-wise with the use of individual RC circuits to resemble sine waves, the frequency of which is easier to detect than that of square waves. Two multiplexers are used to output one of the two available frequencies for the weapon and the lame, based on the selection bit sent by the RPi. The transmitter is powered by the RPi, but a voltage regulator is included in case it needs to be powered by batteries in the future.

Receiver
(add schematic?...should I include any info about the earlier design or shall we just talk about the MCP3008?)

Software

Bluetooth / Timestamp
ADC 
IIR Filtering
Application
QT

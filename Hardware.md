* [Back Home](Home)

## Requirements
Will describe requirements

## System Specifics

The motor drivers are capable of provide 2A per motor, and use PWM control to regulate current. The Max. current to one of the motor coils is controlled by the sense resistors R1-R4, and R7-R10. In order two allow lower power resistors to be used, the hardware design uses pairs of 1W resitors in parallel to for the RSense. R1 and R2 are in parallel, R3 and R4 are in parallel, etc.

The current though the motor coils is determined by:

\[I_s_e_n_s_e = \frac{0.66}{R_s_e_n_s_e}\]

Where:

\[R_s_e_n_s_e = \frac{R_1 \times R_2}{R_1 + R_2}\]

In the BOM, I have chosen two \(1.5\Omega\) resistors, which gives:
\[I_s_e_n_s_e = 0.66 / 0.75 = 0.88A\] Maximum per motor coil. Note that the maximum you should allow here is \(1A\) per coil.

I have chosen the DRV8824PWP Stepper motor driver IC's partly because they allow for 16bit microstepping, allowing for excellent accuracy in the mounts, but also because the have on board thermal protection which shuts the driver down if too much current flows through it, or if it gets to hot. This means that should a fault occur, the IC will not be damaged.

<br>
The power input has a protection diode designed to run at >4A continuously, meaning that it shouldn't heat up and thus doesn't need a heatsink. By using this diode, the board is protected from accidentally connecting a supply with the wrong polarity. Care should be taken when installing the diode to make sure it is the correct way round - the metal tag should be towards the edge of the board.

<br>
The board should be supplied with no more than 15V DC, and no less than 8V DC. For best performance, a 12V DC Supply capable of sourcing 4A should be used. If your motors draw less than 4A, then a lower current supply can be used - Use a supply capable of sourcing \(4 \times I_s_e_n_s_e + 0.5A\).

<br>
There is an onboard LM78L05 Regulator to supply the Atmega IC with a regulated +5v supply. As such, if the power is disconnected, the whole board, except for the USB-Serial port will be shut down. This means that you can reset the board by simply unplugging the power. 

By using an onboard regulator, AstroEQ is compatible with USB hubs which can only supply a small amount of power. The AstroEQ5 board draws <40mA from the USB hub making it a low power class device as the only thing the USB port is supplying is the serial converter.

<br>
At the moment, AstroEQ is only capable of driving Stepper Motors, so is not compatible with mounts which use either Servo or DC Motors. Furthermore, only 2 phase Bipoloar stepper motors are supported, however Unipolar motors can be used by leaving the centre tap unconnected, and 4 phase motors can be connected by wiring pairs of phases in series.

![Wiring stepper motors as bipolar](https://github.com/TCWORLD/AstroEQ/raw/master/WikiFiles/wireConnections.jpg)

<br>				


## Hardware Examples

###A 3D Rendering of the Through Hole Board

####The Top:<br>
![Top of the board](https://github.com/TCWORLD/AstroEQ/raw/master/WikiFiles/Top.jpg)<br>
####The Bottom:<br>
![Bottom of the board](https://github.com/TCWORLD/AstroEQ/raw/master/WikiFiles/Bottom.jpg)<br>
####Put Together:<br>
![Built](https://github.com/TCWORLD/AstroEQ/raw/master/WikiFiles/AstroEQ5.jpg)<br>

## Bill of Materials

###For the Through Hole Version

####Capacitors:
|Qty.	|Value		|Farnell Code	|Description|
|--------|-----------------:|:-----------------|:-----------|
|4 |22p |1100369 |AVX - SR151A220JAR - CAPACITOR, 22PF, 100V|
|2 |10n |1100380 |AVX - SR151C103KAR - CAPACITOR, 0.01UF, 100V|
|4 |100n |1414610 |KEMET - C0603C104K4RACTU - CAPACITOR, 0603, 100NF, 16V, X7R|
|6 |100n |1100367 |AVX - SR205C104KAR - CAPACITOR, 0.1UF, 50V|
|1 |470n |1457660 |KEMET - C320C474M5U5TA - CAPACITOR, 470NF, 50V, Z5U, 2.5MMP|
|3 |100u |9451188 |MULTICOMP - MCGPR25V107M6.3X11 - ALUM ELECT CAP, 100UF, 25V,RADIAL|

####Semiconductors:
|Qty.	|Value		|Farnell Code	|Description|
|--------|-----------------:|:-----------------|:-----------|
|1 |C3D06065A | 1864928 |CREE - C3D06065A - DIODE, SCHOTTKY, 6A, 650V, TO-220|
|1 |1N4148 |9565124 |MULTICOMP - 1N4148. - DIODE, DO-35,100V,150MA|
|4 |Green |1142496 |KINGBRIGHT - L-424GDT - LED, FLAT TOP, 3MM, GREEN|
|3 |Red |1142499 |KINGBRIGHT - L-424HDT - LED, FLAT TOP, 3MM, RED|
|1 |ATMEGA162-16PU |9171169 |ATMEL - ATMEGA162-16PU - IC, 8BIT 16K FLASH MCU, DIP40, 162|
|1 |PIC18F14K50-I/P |1648501 |MICROCHIP - PIC18F14K50-I/P - 8BIT MCU, 16K FLASH, 768 RAM, PDIP20|
|1 |78L05 |1467367 |FAIRCHILD SEMICONDUCTOR - LM78L05ACZX - IC, V REG, 5V|

####Resistors:
|Qty.	|Value		|Farnell Code	|Description|
|--------|-----------------:|:-----------------|:-----------|
|8 |1.5R |1565361 |WELWYN - MFP1-1R5 JI - RESISTOR, 1W 5% 1R5|
|9 |1k |9342400 |MULTICOMP - MF12 1K - RESISTOR, 0.125W 1% 1K|
|2 |10k |9342419 |MULTICOMP - MF12 10K - RESISTOR, 0.125W 1% 10K|

####Crystals:
|Qty.	|Value		|Farnell Code	|Description|
|--------|-----------------:|:-----------------|:-----------|
|1 |16MHz |1842217 |TXC - 9B-16.000MEEJ-B - XTAL, 16.000MHZ, 18PF, HC-49S|
|1 |12MHz |1842203 |TXC - 9B-12.000MAAJ-B - XTAL, 12.000MHZ, 18PF, HC-49S|

####Connectors:
|Qty.	|Value		|Farnell Code	|Description|
|--------|-----------------:|:-----------------|:-----------|
|2 |Footprint |1593421 |MULTICOMP - MC34735 - HEADER, 1 ROW, VERT, 14WAY|
|1 |POWER_JACKPTH |1737246 |MULTICOMP - MJ-179PH - SOCKET, LOW VOLTAGE|
|2 |Socket |1182591 |MULTICOMP - MC-2227-28-06-F1 - SOCKET IC, DIL, TUBE/17, 28WAY|
|2 |DRV8824PWP |1815786 |TEXAS INSTRUMENTS - DRV8824PWP - IC, MOTOR CNTRL, STEPPER, 28HTSSOP|
|1 |AVR_PRG |3418492 |TE CONNECTIVITY / AMP - 826632-3 - HEADER, 2ROW, 6WAY|
|1 |USB Port |1125347 |MOLEX - 565790519 - MINI USB TYPE AB, RECEPTACLE, THT|

Choose only one from these two lines:

|Qty.	|Value		|Farnell Code	|Description|
|--------|-----------------:|:-----------------|:-----------|
|2 |RJ11-4X |3938347 |MH CONNECTORS - MHRJJ64NFRA - SOCKET, RJ11, 6P4C|
|1 |Terminal |1217307 |LUMBERG - KRMC 08 - TERMINAL BLOCK, PCB, 8WAY|



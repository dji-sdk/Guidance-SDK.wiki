# Manifold Installation Notes

These are some notes and observations from configuring the DJI Guidance on the DJI Manifold computer and were valid for hardware received in March 2016.

## USB Connection
The USB instructions are quite smooth for using USB elsewhere.

## UART Connection
In order to get the demonstration code working on the Manifold a couple of modifications are required out of the box. Currently the Guidance only supports 115200 baud on this interface.

### Hardware
The UART cable supplied with the Manifold is a straight 4 wire connector, where Vcc-->Vcc, Tx-->Tx, Rx-->Rx, Gnd-->Gnd. In order to make this connection function, the cable must be modified so that Tx-->Rx.   To do so, use a small flat bladed screw driver on one end of the cable to free the two center wires from the white connector.  Next, reinsert the two pins into the opposite holes (creating a cross-over cable).

#### Software
In the UART Example code in the SDK, you will see a linux subfolder. Go into this subfolder and locate serial.cpp.   Inside this file, the UART device names are hard coded, so change the 3rd one to be /dev/ttyTHS2 which corresponds to the UART connection on the Manifold.
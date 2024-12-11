# Introduction
![The Commander MKII control unit PCB](./assets/wffpage/Controlu.jpg)*The Commander MKII control unit PCB*

The control unit has 3 connectors; a 15 pin male D-sub parallel connector, a 5 pin female DIN serial connector and a 2 pin power supply socket. The Valiant Turtle service manual contains the following circuit schematic for the MKII version:

![
The Valiant Turtle commander circuit schematic](./assets/wffpage/Valiant_Turtle_Commander_MKII_Schematic.png)*
The Valiant Turtle commander circuit schematic*

Since this diagram is low resolution and hard to read (also there are some component values missing) I have recreated the schematic in Eagle CAD including much more detail about the ports and notes about the operation of various parts of the circuit:

![The Valiant Turtle commander circuit schematic in Eagle CAD](./assets/wffpage/Valiant_Turtle_Communicator_Mark_II_schematic_1_0.png)*The Valiant Turtle commander circuit schematic in Eagle CAD*

The service manual also provides a board layout diagram showing the placement of the various components shown in the schematic:

![The Valiant Turtle commander circuit layout](./assets/wffpage/Valiant_Turtle_Commander_MKII_Layout.png)*The Valiant Turtle commander circuit layout*

## DIP Switch Settings

There are three modes that can be selected using the communicators DIP switches:

- 1-ON, 2-ON, 3-OFF, 4-OFF – Serial port communication
- 1-OFF, 2-ON, 3-ON, 4-ON – One byte parallel communication (supports only 1 turtle with ID:0)
- 1-OFF, 2-OFF, 3-ON, 4-ON – Two byte parallel communication (supports up to 4 turtles)

Note that DIP switches 3 and 4 enable the (NOT) data-strobe line on the parallel interface. DIP switches 1 and 2 are read by the communicator’s processor directly.

In two byte parallel communication mode all commands are split into two bytes; the first byte identifies the turtle (to which the command is to be sent) and the second byte contains the command. Two-byte command mode is only supported over the parallel interface.

# Main board
![Turtle mainboard](./assets/wffpage/Mainboard.jpg)*Turtle mainboard*

Similar in design to the to the control unit; the turtle’s main board is a microcontroller based board with IR receivers in the centre. When the turtle is switched to ‘on’ the red LED should light (and the turtle’s eyes), when switched to ‘charge’ the yellow LED should light.

The service manual provides the following circuit diagram for the turtle’s main board:

![Turtle main board schematic](./assets/wffpage/Valiant_Turtle_control_board_schematic_1.png)*Turtle main board schematic*

In addition the service manual also shows the schematic for the various external components such as the motors and batteries as shown in the following diagram:

![Turtle main board electrical connections](./assets/wffpage/Valiant_Turtle_electrical_schematic.png)*Turtle main board electrical connections*

The layout of the various components on the main board are shown in the following diagram (also from the service manual):

![Turtle main board layout](./assets/wffpage/Valiant_Turtle_control_board_layout_1.png)*Turtle main board layout*

# Stepper Motors and wheels
The stepper motors are manufactured by Sterling Instruments Limited and have a phase resistance of 60 Ohms and a step angle of 7 degrees and 30 minutes. The stepper motor and wheel assembly can be seen in the following picture:

![Stepper motor and wheels](./assets/wffpage/IMG_5976.jpg)*Stepper motor and wheels*

# Underside
The underside of the turtle contains the battery compartment covers and a small ball bearing which acts as the front-wheel of the turtle. There are also two DIP switches that are used to set the ID of the turtle (Acornsoft Logo can use up to 4 turtles at once, but each one must have a unique ID):

![The underside of the turtle](./assets/wffpage/IMG_5980.jpg)*The underside of the turtle*

# DIP Switch Settings
There are four IDs that can be selected using the turtle’s DIP switches:

- 1-OFF, 2-OFF – ID:0
- 1-ON, 2-OFF – ID:1
- 1-OFF, 2-ON – ID:2
- 1-ON, 2-ON – ID:3
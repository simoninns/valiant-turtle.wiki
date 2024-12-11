# Communicator Mark II host communication protocol (serial and parallel)
The Valiant Turtle communicator mark II offers both a serial and 8-bit parallel interface to the host computer. In order to reverse-engineer the communication protocol the Acornsoft Logo programming language was used on a BBC Microcomputer along with the Valiant extensions that allow the programming language to control the physical turtle robot.

Since both the serial and the parallel interfaces use the same 8-bit communication protocol, this reverse-engineering allows either interface to be used towards the host.

The communication protocol is effectively one-way; the exception being the handshaking used by both parallel and serial devices. For serial (RS423/RS232) this is well documented (and the communicator supports between 2400 and 4800 baud with 7N1 and 8N1 byte-length/handshaking).

In the case of the parallel interface the BBC uses the user port’s CB2 line bi-directionally for handshaking. The host pulses CB2 low when a byte is ready for the communicator to receive, and the communicator pulses CB2 low once the byte has been read. This style of handshaking is directly supported by the BBC’s 6522 VIA chip (which acts as the interface between the user port and the BBC’s CPU).

Although both the parallel and serial interfaces support 8-bit communication, the Valiant Turtle communicator mark II only uses 7-bits. The most significant bit is always zero when using either 8-bit parallel or 8-bit serial communication.

On the BBC microcomputer it is possible to communicate directly using BASIC via the user port to the Valiant Turtle communicator. The following BBC BASIC code shows a simple example program that configures the user port correctly and sends bytes to the communicator:

```
10 MODE 4
20 REM Set user VIA port B to output
30 &FE62 = &FF
40 REM Set VIA port B handshake mode to pulse
50 &FE6C = &A0
60 PRINT “Byte value in decimal?”
70 INPUT byte%
80 REM Send byte to user VIA port B
90 &FE60 = byte%
100 GOTO 60
```

The first command sent by the host initializes the communicator (and causes the status LED on the communicator to turn off). This command, for compatibility between serial and parallel interfaces is 0b00001101 (0x0D or decimal 13). This is the ASCII code for carriage return (CR). When the ‘FLOOR’ command is sent from Acornsoft logo the host sends two bytes: 0x0D and 0x10 – the second byte is the ‘PENDOWN’ command (this is explained in more detail below).

Analysis of the commands (with the exception of the initialise byte) shows that the 7-bit commands are in fact bit flags that are interpreted by the Turtle’s processor (note that the VT Communicator Mark II does not interpret any commands except the initialise command – all command bytes are passed directly to the IR interface).

The bit flags of the command byte are as follows: AMMPLLRR

- A = This is the most significant bit and is not used (it is also not transferred over the IR link which is 7-bit only)
- MM = This is the motor step sequence indicator and alternates between 10 and 11 in order to step the motors on the turtle
- P = This is the pen state which can either be 0 for pen up or 1 for pen down.
- LL = The left (starboard) motor direction – This can either be 00 for motor off, 10 for motor reverse, 01 for motor forward or 11 for motor on.
- RR = The right (port) motor direction – This can either be 00 for motor off, 01 for motor reverse, 10 for motor forward or 11 for motor on.

Note that the motor direction bits are inverted between the motors. This is because the motors are mounted opposite to each other and therefore the directions are reversed between the motors.

The communication protocol is very basic and for each ‘step’ of the motors there are two commands required, one to start the step and another to stop the step (although both motors can be activated by each command). There is no real ‘command’ for pen up and pen down, this flag can either be set in a separate command, or combined with another command.

In order to illustrate the commands Acornsoft Logo was used to issue the possible actions of the turtle and the parallel port was monitored using a logic analyser. The typical output from the analyser is shown in the diagram below (this is the activity recorded for the FORWARD 1 command):

![Logic analysis of FORWARD 1 from Acornsoft Logo to the Valiant Turtle communicator](./assets/wffpage/VT_FD1.png)*Logic analysis of FORWARD 1 from Acornsoft Logo to the Valiant Turtle communicator*

The following Logo commands we traced and analysed:

FLOOR command – This command initialises the turtle ready for use and sends two bytes:

- 0b00001101 (initialise with ASCII CR)
- 0b00010000 (Pen down)

PENUP command (places the pen down on the paper)

- 0b00000000 (Pen up)

PENDOWN command (lifts the pen up from the paper)

- 0b00010000 (Pen down)

FORWARD 1 command (move the turtle forward 1 Logo unit)

- 0b00011111 (Pen down, power on left motor, power on right motor)
- 0b01010110 (Motor step stage 1, pen down, left motor forward, right motor forward)
- 0b01110110 (Motor step stage 2, pen down, left motor forward, right motor forward)
- Stage 1 and stage 2 commands are then repeated 2 more times (meaning that 1 Logo unit is 3 motor steps)
- 0b00011111 (Pen down, power on left motor, power on right motor)
- 0b00010000 (Pen down, power off left motor, power off right motor)

BACKWARDS 1 command (move the turtle back 1 Logo unit):  
This command is identical to the FORWARD command with the exception of the motor step 1 and 2 commands which are as follows:

- 0b01011001 (Motor step stage 1, pen down, left motor backwards, right motor backwards)
- 0b01111001 (Motor step stage 2, pen down, left motor backwards, right motor backwards)

LEFT 1 command (turn the turtle left 1 degree):

- 0b00011111 (Pen down, power on left motor, power on right motor)
- 0b01010101 (Motor step stage 1, pen down, left motor forward, right motor backwards)
- 0b01110101 (Motor step stage 2, pen down, left motor forward, right motor backwards)
- Stage 1 and stage 2 commands are then repeated 5 more times (meaning that 1 degree is 6 motor steps)
- 0b00011111 (Pen down, power on left motor, power on right motor)
- 0b00010000 (Pen down, power off left motor, power off right motor)

RIGHT 1 command (turn the turtle to the right 1 degree):

As can be imagined, this command is identical to the LEFT command only the left motor is backwards and the right motor is forwards.

Note that Acornsoft Logo (and the Valiant Turtle) support up to 4 turtles controlled by a single communicator. At the time of writing documentation for configuring Logo for multiple turtles was not available. Presumably there is a command or (more likely) a bit pattern in the communication protocol that indicates the required turtle. If possible to recreate, this information will be included in this article at a later point.
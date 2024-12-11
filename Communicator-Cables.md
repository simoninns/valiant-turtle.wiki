# Serial
The serial connector for the BBC Micro requires that the the RTS and CTS lines are linked together.

```
BBC Micro -> Valiant Communicator
1 GND -> 4
2 CTS -> NC (see note)
3 TD  -> 1
4 RD  -> NC
5 RTS -> NC (see note)

Note: Pins 2 and 5 on the BBC should be connected together
```

In order to use a serial connection the control unit needs to be configured for the Valiant Mover software on a serial interface. There are 4 switches on the side of the unit which should be set as: 1-ON, 2-ON, 3-OFF and 4-OFF. Furthermore the two switches on the base of the turtle should be set to OFF.

Whilst the cable shown above works perfectly with a BBC Micro there are other connections available from the controller board (I constructed the cable before performing a more detailed reverse-engineering of the controller circuitry). The Eagle CAD schematic of the controller gives a detailed view of the available serial port signals that may assist if you are attempting to connect the turtle to other types of computer.

Communicator DIP: 1 ON, 2 ON, 3 OFF and 4 OFF

![Serial Cable Wiring](./assets/Valiant-turtle-serial-cable.png)

# Parallel to BBC Userport
If you want to use the turtle with languages such as Acornsoft’s logo, the turtle must be controlled using a parallel cable (connected to the BBC Micro’s user port) rather than serial.

```
1-OFF, 2-ON, 3-ON, 4-ON – One byte parallel communication (supports only 1 turtle with ID:0)
1-OFF, 2-OFF, 3-ON, 4-ON – Two byte parallel communication (supports up to 4 turtles)
```

BBC micro User Port to Valiant Turtle DB15:

    01 (+5V) -> Not connected
    02 (CB1) -> Pin 14 (DTR/BUSY)
    03 (+5V) -> Not connected
    04 (CB2) -> Pin 15 (!Data strobe)
    05 (0V) -> Not connected
    06 (PB0) -> Pin 1 (DAT1)
    07 (0V) -> Not connected
    08 (PB1) -> Pin 2 (DAT2)
    09 (0V) -> Pin 9 (signal 0V)
    10 (PB2) -> Pin 3 (DAT3)
    11 (0V) -> Not connected
    12 (PB3) -> Pin 4 (DAT4)
    13 (0V) -> Not connected
    14 (PB4) -> Pin 5 (DAT5)
    15 (0V) -> Not connected
    16 (PB5) -> Pin 6 (DAT6)
    17 (0V) -> Not connected
    18 (PB6) -> Pin 7 (DAT 7)
    19 (0V) -> Not connected
    20 (PB7) -> Pin 8 (DAT 8)

# Parallel test program
The following BBC Micro code outputs 0-255 to the userport using VIA handshaking simulating how the turtle software communicates (for assisting with parallel testing)
```
   10MODE 0
   20DIM PROG 500
   30OSBYTE=&FFF4
   40counter=&70:?counter=0
   50handler_calls=&71:?handler_calls=0
   60old_irq=&80
   70:
   80FOR I%=0 TO 3 STEP 3
   90  P%=PROG
  100  [ OPT I%
  110    .init
  120    LDA #&FF:STA &FE62 \\ VIA B to output
  130    LDA #&A0:STA &FE6C \\ VIA B handshake pulse
  150    SEI \\ Disable CPU IRQs
  160    LDA #&10:STA &FE6E \\ Enable CB1 interrupt
  180    LDA &204:STA old_irq
  190    LDA &205:STA old_irq+1 \\ Store old IRQ vector
  210    LDA #(handler MOD 256):STA &204
  220    LDA #(handler DIV 256):STA &205
  240    CLI \\ Enable interrupts
  250    RTS
  270    .handler
  280    LDA &FC:PHA
  290    INC handler_calls \\ Just to see if IRQ is firing
  310    LDA &FE6D
  320    AND #&10 \\ Check bit 4 of IFR
  330    BEQ return_to_os
  350    INC counter
  360    LDA counter:STA &FE60 \\ Output counter to VIA
  380    LDA counter
  390    BEQ stopints \\ Stop ints when counter wraps
  400    JMP return_to_os
  420    .stopints
  430    SEI
  440    LDA #&00:STA &FE6E \\ Disable CB1 interrupt
  450    LDA old_irq:STA &204
  460    LDA old_irq+1:STA &205 \\ Restore old IRQ vector
  470    CLI
  490    .return_to_os
  500    PLA:STA &FC
  510    JMP (old_irq)
  520  ]
  540NEXT I%
  550:
  560REM Set up VIA handshake IRQ
  570CALL init
  580:
  590REM Send the first byte to kick off the transfer
  600?&FE60 = 0
```

# Parallel to C64 Userport

# Parallel
UNTESTED! I managed to make a test cable and find a copy of MIT Logo for the C64 but according to the PDF instructions there should be a Valiant Turtle Software disc with an extension for the C64.  I can't find any trace of this on-line, so I'm unable to test this further.

C64 User Port to Valiant Turtle DB15:
```
DATASTROBE is signal from Valiant to C64 (CB2 on BBC) -> /FLAG
DTR/BUSY is signal from C64 to Valiant (CB1 on BBC) -> /PC

Pin 	Name 	Valiant
1 	GND 	10, 9 & 0 (shield)
2 	+5V 	NC
3 	/RESET 	NC
4 	CNT1 	NC
5 	SP1 	NC
6 	CNT2 	NC
7 	SP2 	NC
8 	/PC2 	14 BUSY
9 	ATN 	NC
10 	9VAC 	NC
11 	9VAC 	NC
12 	GND 	10, 9 & 0 (shield)
A 	GND 	10, 9 & 0 (shield)
B 	/FLAG2 	15 nDATASTROBE
C 	PB0 	1 DAT0
D 	PB1 	2 DAT1
E 	PB2 	3 DAT2
F 	PB3 	4 DAT3
H 	PB4 	5 DAT4
J 	PB5 	6 DAT5
K 	PB6 	7 DAT6
L 	PB7 	8 DAT7
M 	PA2 	NC
N 	GND 	10, 9 & 0 (shield)
```

## From 6526 datasheet:
Handshaking on data transfer can be accomplished using the /PC output pin and the /FLAG input pin. /PC will go low for one cycle following a read or write of PORT B. This signal can be used to indicate "data ready" at PORT B or "data accepted" from PORT B. Handshaking on 16-bit data transfers (using both PORT A and PORT B) is possible bu always reading or writing PORT A first. /FLAG is negative edge sensitive input which can be used for receiving the /PC output from another 6526, or as a general purpose interrupt input. Any negative transition on /FLAG will set the /FLAG interrupt bit.
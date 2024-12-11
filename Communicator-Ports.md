# Parallel
Low density DB15 male socket without shielding:
```
01 - Parallel_DAT1
02 - Parallel_DAT2
03 - Parallel_DAT3
04 - Parallel_DAT4
05 - Parallel_DAT5
06 - Parallel_DAT6
07 - Parallel_DAT7
08 - Parallel_DAT8
09 - GND
10 - GND
11 - Invert ACK
12 - Invert BUSY
13 - RTS/nACK/nDAC (not Data Acknowledge)
14 - DTR/BUSY/nRFD (not Ready For Data)
15 - nDatastrobe/DAV
```
Note: Pins 11 and 12 invert pins 13 and 14 respectively when pulled down (and should generally be left floating/disconnected)

# Serial
5 Pin 180 degree DIN connector (shield is GND)
```
1 - Data_In (Rx)
2 - IROP
3 - RTS
4 - GND
5 - DTR
```
Note: IROP seems to be some type of signal output from the processor.  Most likely InfraRed Operating - it is generally disconnected.
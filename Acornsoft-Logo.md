# Documentation
![Logo](./acornsoft_docs/Acornsoft Logo - Logo on the BBC Microcomputer and Acorn Electron.pdf)

![Introduction to Logo](./acornsoft_docs/Acornsoft Logo - Introduction to Logo on the BBC Microcomputer and Acorn Electron.pdf)

![Extensions and examples](./acornsoft_docs/Acornsoft Logo - Extensions and examples.pdf)

![Extensions and examples leaflet](./acornsoft_docs/Acornsoft Logo - Extensions and examples leaflet.pdf)

![Inserting the Logo ROMs leaflet](./acornsoft_docs/Acornsoft Logo - Inserting the Logo ROMs leaflet.pdf)

# Extension reference
## VALIANT
This is the extension for the VALIANT floor turtle. It supports standard primitives for floor turtles, namely :
- FORWARD (FD)
- BACK (BK)
- LEFT (LT)
- RIGHT (RT)
- PENDOWN (PD)
- PENUP (PU)
- PENUPQ
- EXPLORE
- FLOOR
- HOOT
- SCREEN
- SENSE

and two special primitives:
- SELECT
- SELECTED

FORWARD 1 moves approximately 1 mm.

HOOT uses the computer's speaker.

There are no sensors and so SENSE <n> returns "FALSE.

`EXPLORE <distance>` runs until ESCAPE is pressed or the `<distance>` is covered; it returns the length covered.

It is possible to drive up to four turtles . The turtle selected initially is number 0.  Other turtles can be selected by typing SELECT <n> (where <n> is in the range O to 3).

SELECTED returns the number (0 to 3) of the VALIANT turtle currently selected.

## MOS
This contains the machine code interface functions:
- CALL
- DASIZE
- DATAAREA
- HEX

## MULT
This is the multiple turtle extension. It contains the following:
- ALIVEQ
- FORGET
- HATCH
- TELL
- TURTLES
- WHO

## Loading extensions
Load any required extension as you would a program, for example:
```
LOAD "CALC
```
Do not load extensions repeatedly, since each time you use up more workspace.

If you want your program to have access to a particular extension include a command such as the following:
```
IF NOT PRIMITIVEQ "ASN [LOAD "CALCJ
```
Extensions are not saved with your program.

# Interface to machine functions
The BBC Microcomputer and Acorn Electron have a wide range of machine functions which can be accessed using 'OSBYTE calls'. They are described and listed in detail in the User Guide for your computer and will not be repeated here.

You can access these functions from Logo using the OSBYTE, CALL, DATAAREA, DEPOSIT , HIBYTE , LOBYTE and EXAMINE primitives. You can also access machine code routines from Logo using the CALL command.

## Summary of primitives
Primitive

- CALL - Calls a machine code routine
- DASIZE - Returns the size of the data area in bytes
- DATAAREA - Returns byte address of a data area
- DEPOSIT - Changes contents of memory
- EXAMINE - Examines contents of memory
- HEX - Returns decimal value of a hexadecimal number
- HIBYTE - Returns the most significant byte of a two byte value
- LOBYTE - Returns the least significant byte of a two byte value
- OSBYTE - Performs an OSBYTE call

## Primitives
### CALL
CALL <n>

This primitive calls a machine code routine. <n> must be a signed 16-bit integer (it is often convenient to use HEX to specify this address. Thus to call OSWORD (hex FFF1), either of the following could be used :

```
CALL -15
CALL HEX "FFF1
```

but not:

`CALL 65521`

since this is an unsigned 16-bit integer.

On entry to the machine code, the A, X and Y registers are set up from bytes 0, 1 and 2, respectively, of DATAAREA.

On return, bytes 0 to 3 are set up from the A, X, Y and P registers respectively. If a MOS fault has occurred, byte 3 of DATAAREA is set to 255 (the P register can never have this value at any other time) and byte 1 contains the fault number. In this case, bytes 2 and 3 of DATAAREA are undefined. If a fault has occurred, any ESCAPE condition will have been acknowledged.

Note that incorrect use of CALL ca n crash the system or cause random errors.

CALL is in the extension MOS.

### DASIZE
Returns the size of the data area in bytes.

DASIZE is in the extension MOS.

### DATAAREA
```
DATAAREA
DATAAREA <n>
```

This returns the byte address of a data area for use by your Logo program . The address is a signed integer in the range 0 to 32767 and its position is allocated by Logo. If <n> is specified, an area of size <n> bytes is allocated. If you ask for an area for which there is insufficient memory available, an error will be
generated.

Logo can allocate only one such area at a time. If you need space for two or more purposes , you should obtain sufficient space for all purposes and allocate its use within your program.

If the data area is to be used by CALL with a command such as the following:

`CALL :OSWORD`

bytes 0 to 3 of the data area will be used by CALL.

DATAAREA is in the extension MOS .

### DEPOSIT
`DEPOSIT <n> <n>`

This command allows you to change the contents of the computer's memory.

The first input is a byte address and it must be a signed 16-bit integer , as for CALL. The second input is the value to be deposited. If this is greater than 255, the least significant eight bits are used.

Note that incorrect use of DEPOSIT can crash the system or cause random errors.

### EXAMINE
`EXAMINE <n>`

This command allows you to look at the contents of the computer's memory.

<n> is a byte address and it must be a signed 16-bit integer, as for CALL. It can take the form of an 'absolute' address, for example:

`PRINT EXAMINE 16132`

or a 'relative' address:

`PRINT EXAMINE DATAAREA + 23`

### HEX
`HEX <word>`

Returns the decimal value of <word> as a signed integer. HEX is in the extension MOS.

Example

```
PRINT HEX "FFF4
-12
```

### HIBYTE
`HIBYTE <n>`

Returns the most significant byte of a two byte value given by <n>.

Example
```
PRINT HIBYTE 1000
3
```

### LOBYTE
`LOBYTE <n>`

Returns the least significant byte of a two byte value given by <n>.

Example
```
PRINT LOBYTE 1000
232
```

### OSBYTE
```
OSBYTE <integer>
OSBYTE <integer> <integer> <integer>
```

Calls the operating system OSBYTE routine. The inputs are , respectively, the A, X and Y registers and the X, Y registers can be omitted.

The value returned is an integer which is made up of the contents of the X and Y registers . The X register contents are in the low byte of the call and can be accessed using LOBYTE . The Y register contents are in the high byte of the call and can be accessed using HIBYTE.

For further details of OSBYTE calls, refer to the User Guide for your computer.

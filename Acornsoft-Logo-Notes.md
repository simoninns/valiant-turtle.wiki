# Calling OS Functions
The following Logo procedure shows how to make a system call:

```
TO READCHAR
LOCAL "BLOCK (DATAAREA 15) + 5
DEPOSIT DATAAREA 10
DEPOSIT DATAAREA + 1 LOBYTE :BLOCK
DEPOSIT DATAAREA + 2 HIBYTE :BLOCK
DEPOSIT :BLOCK :CHAR
CALL HEX "FFF1
OP :BLOCK + 1
END
```
# Code commenting
The manual doesn't give any reference to comments. They are lines that begin with \"\\", for example:
```
\ This is a logo comment
```
# Exiting interrupted code
If LOGO is interrupted you can continue using the CO command.  If you don't want to continue, use the command 

```
THROW "TOPLEVEL
```

to return to the top-level.

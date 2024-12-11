## Communicator Mark II Infrared protocol

The communicator is responsible for receiving the 7-bit commands from the host and transmitting them to the robot using an infrared link. The infrared link is unmodulated and uses 2.5uS pulses of light to communicate to the robot (note that the link is one-way, communication from the robot to the communicator is not possible). Since the light is a fixed 2-2.5uS pulse the communication is performed by varying the period of the pulses (i.e. the time between sending pulses). This involves the communicator sending a ‘lead-in’ pulse to begin communication, followed by the data and, finally, the lead-out pulses to complete communication.

The IR communication data is a simple copy of the 7-bits received by the communicator from the host; the communicator’s processor does not attempt to interpret the commands before sending, i.e. the communicator will send any bit pattern specified by the host. This fact allows the IR protocol to be reverse engineered by sending sets of known shifting bit patterns to the communicator and analysing the pulse and period output from the infrared transmission stage of the circuitry.

The employed protocol is not a simple ‘mark and space’ style protocol (where one period is used to represent 1 and another for 0). Instead, the communicator uses a programmatic method of encoding that seems to be designed to ensure that the average frame-length of each transmitted byte does not vary too much between bit patterns (i.e. in a simple mark and space protocol the transmission frame-length of 0b0000000 would vary significantly from 0b1111111). In addition, the communication uses a parity indicator as the lead-out pulses, this allows the robot to ensure that it only processes commands that have been reliably received.

The following logic analyser diagram shows the output of P24 (pin 35 of the 80C49 processor) that is connected to the input stage of the infrared transmission circuitry activated by sending a byte with a value of 32 to the communicator:

![Output of P24 on the 80C49 when sending a byte with value 32 over the IR link](./assets/wffpage/VT_IR_output_32.png)*Output of P24 on the 80C49 when sending a byte with value 32 over the IR link*

As can be seen from the logic analysis the byte is sent via the infrared interface starting with the least significant bit of the byte.

Since the encoding is programmatic, it is best described using an example program that accepts a 7-bit value (in the normal order of MSB to LSB) and then produces the sequence of period lengths required to transmit the data to the robot over IR. An example of this is given in the C code program below (this can be compiled and run in any GCC environment):

```
/************************************************************************
    vtIRencoder.c
    
    Valiant Turtle IR data encoder emulator
    Copyright (C) 2016 Simon Inns

    The Valiant Turtle IR data encoder emulator is free software: you
    can redistribute it and/or modify it under the terms of the GNU
    General Public License as published by the Free Software Foundation,
    either version 3 of the License, or (at your option) any later
    version.

    This program is distributed in the hope that it will be useful,
    but WITHOUT ANY WARRANTY; without even the implied warranty of
    MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
    GNU General Public License for more details.

    You should have received a copy of the GNU General Public License
    along with this program.  If not, see <http://www.gnu.org/licenses/>.

    Email: simon.inns@gmail.com

************************************************************************/

#include <stdio.h>
#include <stdint.h>
#include <stdbool.h>

// This code emulates the Valiant Turtle Communicator Mark II infra-
// red output encoding.  The timing periods are based on the output
// from P24 of the 89C49 processor.  Note that the actual IR pulses
// and periods are slightly different due to the effect of IC2
// (a 4013N flip-flop).

// Function to test if a bit is set to 1 in a byte
bool isBitSet(uint8_t value, uint8_t bitIndex)
{
	return (value & (1 << bitIndex)) != 0;
}

// Function to calculate the parity of a byte
// Returns 0 if parity is odd and 1 if parity is even
uint8_t parity(uint8_t x)
{
   uint8_t y;
   
   y = x ^ (x >> 1);
   y = y ^ (y >> 2);
   y = y ^ (y >> 4);
   y = y ^ (y >> 8);
   y = y ^ (y >>16);

   return y & 1;
}

// Main function
int main(void)
{
	// The input value between 0 and 127 (7 bits)
	uint8_t value;
	
	// Pointer to the next bit to transmit
	uint8_t bitPointer;
	
	// Note: The data is sent LSB first, so transmission is from
	// bit 0 to bit 6 (7-bit data).  Bit 7 should always be 0
	
	for (value = 0; value < 128; value++)
	{
		// Start of frame
		bitPointer = 0;
		printf("%3d: ", value);
		
		// Send the lead-in period
		//
		// This is 60 if bit 0 is a 0 or 35 if bit 0 is a 1
		if (isBitSet(value, bitPointer)) printf("35,");
		else printf("60,");
		
		// Send the data bit periods
		for (bitPointer = 0; bitPointer < 7; bitPointer++)
		{
			// If the current bit is 0 and the next bit is 0 output 75 uS period
			if (isBitSet(value, bitPointer) == 0 && isBitSet(value, bitPointer+1) == 0)
				printf("75,");
				
			// If the current bit is 0 and the next bit is 1 output 50 uS period
			if (isBitSet(value, bitPointer) == 0 && isBitSet(value, bitPointer+1) == 1)
				printf("50,");
				
			// If the current bit is 1 and the next bit is 0 output 100 uS period
			if (isBitSet(value, bitPointer) == 1 && isBitSet(value, bitPointer+1) == 0)
				printf("100,");
				
			// If the current bit is 1 and the next bit is 1 output 75 uS period
			if (isBitSet(value, bitPointer) == 1 && isBitSet(value, bitPointer+1) == 1)
				printf("75,");
		}
		
		// Send the lead-out periods
		//
		// If the parity is even the lead-out periods are 50, 75 and 75
		// If the parity is odd the lead-out periods are 50, 75 and 100
		if (parity(value) == 1) printf("50,75,75");
		else printf("50,75,100");
		
		// End of frame
		printf("\r\n");
	}
	
	return 0;
}
```

Note that the timing on P24 is not the actual timing of the pulses and periods over the IR link. The transmission circuitry causes the pulses to be around 2-2.5 uS and adds around 5 uS to the period lengths.

## IR Receiver component
The IR receiver component used in the original Valiant Turtle robot is as follows:

- BPW41N
- Daylight blocking filter at 940nm
- 870 to 1050 nm

https://www.vishay.com/docs/81522/bpw41n.pdf
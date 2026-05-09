# ISA-Computer-Architecture-Breakdown

## Project Documentation: 32-bit Nibble Reversing Password Validator

## Overview
The program takes a 32-bit integer input (the "passnumber") from register R0 and processes it through a loop that reverses the order of its 8 nibbles (4-bit chunks). The result is compared against a hard-coded constant stored in memory. Access is granted if the reversed input matches that constant.

## Line-by-Line Technical Analysis

### 1. Initialization Phase
#### 0x100: ADDC(R31, 0x8, R2)

* Purpose: Initialize the loop counter.

* Action: Adds 8 to the zero register (R31) and stores it in R2. Since a 32-bit word has 8 nibbles, the loop is set to run 8 times.

#### 0x104: ADDC(R31, 0x0, R1)

* Purpose: Initialize the result accumulator.

* Action: Sets R1 to 0. This register will eventually hold the full reversed 32-bit value.

### 2. The Processing Loop (Nibble Reversal)

#### 0x108: ANDC(R0, 0xF, R3)

* Purpose: Extract the lowest nibble.

* Action: Performs a bitwise AND between the input (R0) and 0xF (binary 1111). This isolates the rightmost 4 bits and saves them in R3.

#### 0x10C: SHLC(R1, 0x4, R1)

* Purpose: Make space in the result.

* Action: Shifts the current accumulated result in R1 left by 4 bits. This creates a "hole" of four zeros at the end of the register.

#### 0x110: OR(R3, R1, R1)

* Purpose: Insert the extracted nibble.

* Action: Uses a bitwise OR to drop the nibble stored in R3 into the empty space created in R1.

#### 0x114: SHRC(R0, 0x4, R0)

* Purpose: Prepare the next nibble.

* Action: Shifts the original input in R0 right by 4 bits. This moves the next nibble into the lowest position for the next loop iteration.

### 3. Loop Control

#### 0x118: SUBC(R2, 0x1, R2)

* Purpose: Decrement the counter.

* Action: Subtracts 1 from R2.

#### 0x11C: BEQ(R2, 0x0002, R31)

* Purpose: Check for loop completion.

* Action: If R2 is zero (8 iterations complete), it branches forward by 2 instructions to address 0x128, exiting the loop.

0x120: BEQ(R31, -7, R31)

Purpose: Repeat the loop.

Action: Since R31 is always 0, this is an unconditional jump backward to address 0x108 to process the next nibble.

4. Validation Phase

#### 0x124: 0xA4230800

* Purpose: Data storage.

* Action: This is not an instruction but a constant stored in memory.

#### 0x128: LD(R31, 0x124, R2)

* Purpose: Load the target password.

* Action: Loads the constant 0xA4230800 from memory into R2.

#### 0x12C: CMPEQ(R1, R2, R1)

* Purpose: Final Comparison.

* Action: Compares the reversed result in R1 with the target in R2. If they are equal, R1 is set to 1 (Access Granted); otherwise, it is set to 0 (Access Denied).

<img width="369" height="384" alt="image" src="https://github.com/user-attachments/assets/558ea953-e017-4b2f-bc3d-b52305e38d9e" />

## Conclusion
The valid "passnumber" must be the nibble-reversed version of the constant 0xA4230800.
Reversing the nibbles yields the required input: 0x0080324A.

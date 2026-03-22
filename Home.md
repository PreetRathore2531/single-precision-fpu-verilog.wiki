# Single Precision FPU - Documentation

## Overview

This project implements an IEEE-754 compliant single precision Floating Point Unit (FPU) in Verilog. The design focuses on multiplication and handling of special cases such as NaN, Infinity, Zero, and Subnormal numbers.

## Architecture

The FPU is divided into the following blocks:

- Input decoding
- Special case handling
- Sign calculation
- Exponent processing
- Mantissa multiplication
- Normalization
- Result generation

## Data Format

IEEE-754 single precision format:

- Sign: 1 bit
- Exponent: 8 bits
- Mantissa: 23 bits

## Special Cases

The design handles:

- Zero
- Infinity
- NaN (qNaN and sNaN)
- Subnormal numbers

## Modules

### fpu_decoding
- Identifies number type
- Extracts exponent and mantissa conditions

### fpu_mul
- Performs multiplication
- Handles exponent addition and mantissa multiplication
- Applies normalization

## Workflow

1. Decode inputs
2. Check special cases
3. Perform multiplication
4. Normalize result
5. Output final value

## Future Work

- Addition/Subtraction unit
- Division unit
- Rounding modes
- Pipeline implementation
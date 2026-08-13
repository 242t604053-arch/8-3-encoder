# 8-to-3 Encoder

A digital logic design project implementing an 8-to-3 binary encoder using Verilog HDL.

## Overview

An 8-to-3 encoder converts one of eight input signals into a corresponding 3-bit binary output.

The encoder has:

- 8 input lines: D0 to D7
- 3 output lines: Y2, Y1, Y0

The input is assumed to be one-hot, meaning only one input should be HIGH at a time.

## Block Diagram

```text
             +-------------------+
D0 --------->|                   |
D1 --------->|                   |
D2 --------->|                   |
D3 --------->|                   |
D4 --------->|    8-to-3         |------> Y2
D5 --------->|    ENCODER        |------> Y1
D6 --------->|                   |------> Y0
D7 --------->|                   |
             +-------------------+
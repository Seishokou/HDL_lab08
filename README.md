# Lab 08: Shift Registers and Serial Data

## Objective

Build a 4-bit shift register with parallel load and serial input.

## Theory

Shift registers move data one bit at a time. They are used in serial communication, data delay, and bit manipulation circuits.

## Commands

```bash
iverilog -o sim.out shift_register.v tb_shift_register.v
vvp sim.out
code lab08_shift_register.vcd
# fallbacks:
surfer lab08_shift_register.vcd
gtkwave lab08_shift_register.vcd
```

## Waveform Checklist

- Confirm `load` copies `parallel_in` into `q`.
- Confirm `direction = 0` shifts right and `serial_in` enters the left side.
- Confirm `direction = 1` shifts left and `serial_in` enters the right side.
- Confirm `serial_out` shows the bit leaving the selected shift direction.

## Analysis Answers

1. When `load` is high, `q` copies the value on `parallel_in`.
2. `serial_out` shows the bit leaving the register. It is `q[0]` during right shifts and `q[3]` during left shifts.
3. When `load` is low, `q` shifts by one bit on each rising clock edge. For right shift, `serial_in` enters `q[3]`; for left shift, `serial_in` enters `q[0]`.

## Challenge

The shift register includes a `direction` input. Use `direction = 0` to shift right and `direction = 1` to shift left.

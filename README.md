# ECE 230L Final Project – Digital Stopwatch and Timer

## Project Overview

We designed a digital stopwatch and timer using Verilog on the Basys 3 FPGA board. The stopwatch counts from 0 to 59 and then returns to 0. The timer loads a starting value and counts down to 0. Both counters support starting, pausing, resuming, and resetting.

We used a clock divider to convert the board's 100 MHz clock to 1 Hz so that the selected counter updates once per second. The seven-segment display shows the selected counter in decimal, while the LEDs show the binary values of both counters.

## Board Controls

| Input / Output | Function |
| --- | --- |
| BTN C | Reset both counters to zero |
| SW0 | Select mode: 0 = stopwatch, 1 = timer |
| SW1 | Run (1) or pause (0) |
| SW2 | Load the timer value |
| SW15–SW10 | Set the timer's starting value in binary |
| LED15–LED10 | Display the timer value in binary |
| LED8–LED3 | Display the stopwatch value in binary |
| LED9, LED2–LED0 | Unused (off) |

To set the timer to 10 seconds, turn on SW0, SW13, and SW11 with SW1 off. Keep the other value switches off. Turn on SW2 until the value is loaded, then turn SW2 off and turn SW1 on to start the countdown.

## Project Files

- `stopwatch.v`: Modulo-60 up counter with asynchronous reset.
- `timer.v`: Down counter with synchronous load, asynchronous reset, and zero protection.
- `top.v`: Connects the modules, handles mode selection, and controls the display and LEDs.
- `clk_div.v`: Divides the board clock to 1 Hz.
- `seven_segment_inf.v`: Converts the selected count into seven-segment display signals.
- `constraints.xdc`: Basys 3 pin assignments.
- `test.v`: Provided testbench for functional verification.

## Testing

The provided testbench covers nine test cases: reset, stopwatch run, pause, resume, wraparound, timer load, countdown, holding at zero, and mode switching. In Vivado, add `test.v` as a simulation source, select `test` as the simulation top, and run the behavioral simulation. The clock divider is bypassed during simulation to make testing faster.

## Feedback and Reflection

During our demonstration, we were asked why we used a shared reset instead of separate resets for the stopwatch and timer. We chose a shared reset because it kept the design simple and met the project requirements. However, separate resets would give users more control by allowing one counter to be reset without losing the value of the other. This would be a useful improvement if we were to extend the project.

Overall, this final project was a good way to apply the skills we learned throughout the semester. It helped us better understand counters, clock dividers, control signals, and how different Verilog modules work together on an FPGA.

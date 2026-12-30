# Microcontroller LED Control — Countdown Timer

An interrupt-driven countdown timer for the PIC24F16KA101 microcontroller. Three push buttons set and control the timer, an LED shows its state, and the time is printed to a serial terminal over UART.

## Authors

Faria Mobeen, Fabiha Tuheen, Mobha Khan

`UART2.c`, `UART2.h` and `ChangeClk.h` carry separate author credits in their file headers.

## Tech Stack

- C
- Microchip XC16 compiler, MPLAB X project
- PIC24F16KA101

## Features

| Control | Pin | Action |
|---|---|---|
| PB1 | RA2 | Add minutes |
| PB2 | RA4 | Add seconds |
| PB3 | RB4 | Start or pause; hold to reset |

- LED on RB8 blinks during the countdown and stays on when it ends
- Terminal shows `m : s`, with an `ALARM` message at zero
- Waits in low-power idle mode between button presses
- Runs from the 32 kHz clock

## Project Structure

```text
AppProject/
├── main.c         # configuration bits and main loop
├── IOs.c          # buttons, timer logic, display, interrupt handler
├── TimeDelay.c    # Timer2 delay
├── ChangeClk.c    # clock switching
├── UART2.c        # serial output
└── nbproject/     # MPLAB X project files
```

## Getting Started

1. Open `AppProject` in MPLAB X with the XC16 compiler installed.
2. Build the project and program a PIC24F16KA101.
3. Connect a serial terminal to UART2 (TX on RB0).

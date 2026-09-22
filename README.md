# Smart Home IoT Controller (TM4C123 · ARM Cortex-M4)

Bare-metal firmware for a TI **TM4C123GH6PM** that controls a mains lamp and plug through relays, monitors room temperature with an over-heat buzzer alarm, and reports the door state from a magnetic reed switch. Everything is driven from a **Python desktop GUI over UART**.

![prototype](Pictures/prototype.jpeg)

## How it works
The PC GUI (`gui.py`, Tkinter + pyserial) sends one-byte commands over **UART0 at 9600 baud**. The MCU runs a small state machine keyed on the last command:

| Command | Mode | Hardware |
|---|---|---|
| `T` | Temperature monitor: stream °C back to the GUI, buzzer above threshold | LM35 → ADC0, buzzer |
| `L`, then `C` / `E` | Lamp, app on / off. The app signal is **XOR-ed with a physical wall switch** (PA4), so either one toggles the lamp, like a two-way staircase switch | Relay via BJT driver on PA2 |
| `P`, then `A` / `B` | Plug on / off | Relay via BJT driver on PC5 |
| `D` | Door monitor | MC-38 magnetic reed switch on PB3 |

While in a mode, the firmware polls the UART RX FIFO without blocking, so a new command switches modes immediately.

| | |
|---|---|
| ![lamp circuit](Pictures/lamp_circuit.png) | ![plug circuit](Pictures/plug_circuit.png) |
| Lamp relay circuit | Plug relay circuit |

Flowchart: [`Pictures/flowchart.png`](Pictures/flowchart.png) · Full report: [`docs/Embedded_Report.pdf`](docs/Embedded_Report.pdf)

## Build & run
1. Open the IAR Embedded Workbench project in `IAR/IAR/simulator-iar/` (or `simulator-iar/` for the simulator build), then build and flash to the TM4C123 LaunchPad.
2. `pip install pyserial`, set the COM port in `gui.py`, then run `python gui.py`.

## My role
Introduction to Embedded Systems course project (CSE211, Ain Shams). I designed the lamp and plug relay circuits and wrote the firmware.

## Tech
`C` · `ARM Cortex-M4 (TM4C123GH6PM)` · register-level GPIO/ADC/UART · `IAR Embedded Workbench` · `Python` · `Tkinter` · `pyserial`

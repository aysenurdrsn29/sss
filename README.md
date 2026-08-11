#  MIPS Assembly Piano Tiles

A bare-metal rhythm game written entirely in MIPS Assembly. You play Beethoven's "Ode to Joy" by hitting the right piano keys at the right time. 

Built completely from scratch with no external libraries—just direct VRAM manipulation and hardware interrupts.

* **Interrupt-Driven I/O:** Uses MMIO keyboard interrupts (via `.ktext` handler) instead of a messy polling loop, ensuring zero input lag.
* **Custom Graphics Engine:** Draws the UI and piano keys by writing pixels directly to memory (`0x10008000`), using bitwise shifts for fast coordinate calculations.
* **MIDI Audio:** Generates real time piano sounds using MIPS syscalls.
* **Difficulty:** 3 levels with increasing speed, note counts, and a real-time dynamic score bar.

## Controls
* **`Space`**: Start the game / Move to the next level
* **`1` to `6`**: Play the piano notes (Do, Re, Mi, Fa, Sol, La)

## How to Run
To run this, you'll need the **MARS MIPS Simulator** with two built-in tools enabled and connected.

**1. Setup Bitmap Display (Tools -> Bitmap Display)**
* Unit Width / Height: `8`
* Display Width / Height: `512`
* Base Address: `0x10008000 (global data)`

**2. Setup Keyboard MMIO (Tools -> Keyboard and Display MMIO Simulator)**

> **Important** Don't forget to click the **"Connect to MIPS"** button on both tools before assembling and running the code.

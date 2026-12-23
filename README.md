# fpga-nios-avalon-uart

Coursework snapshot of a Nios II system that accesses a custom Avalon-mapped UART.

## English summary

This repository contains a Platform Designer (Qsys) description of a Cyclone II Nios II system and C helper routines that read and write UART registers through the Avalon memory map. The snapshot is incomplete: Quartus project files, UART RTL, generated HDL, the Nios II board support package, and an application `main` are not included. The helper routines originated as course material and are not presented as original personal RTL.

## What this repository contains

| Path | Role |
| --- | --- |
| `coursework/niosii_system.qsys` | Qsys system for device `EP2C5AT144A7` (Cyclone II). Components include a 50 MHz clock source, Nios II, on-chip RAM, JTAG UART, an 8-bit PIO, and a custom `uart_rs232_avalon` peripheral. The Qsys file names the Quartus project `nios_uart_avalon_sw.qpf`. |
| `coursework/additional_routines/uart_routines.c` | Nios II C helpers that enable or disable RX/TX, set baud rate and data-bit count, and wait until the RX FIFO is not empty. |
| `coursework/additional_routines/uart_routines.h` | Register offsets and function prototypes for those helpers. |

The helpers use Nios II HAL headers (`system.h`, `io.h`, `alt_types.h`) and the generated base address `UART_RS232_AVALON_BASE`. They assume the UART is already present in a generated BSP.

Register offsets defined by the header:

- `UAR_COM_CONFIG` (`0x00`)
- `UAR_FIFO_RX` (`0x01`)
- `UAR_FIFO_TX` (`0x02`)
- `UAR_DATA_RX` (`0x03`)
- `UAR_DATA_TX` (`0x04`)
- `UAR_IRQ` (`0x05`)

Supported baud-rate arguments in `setBaudRate`: 2400, 4800, 9600, and 19200. Any other value writes divisor `0`.

## Source and overlap

The UART helper files are course material. The original file headers carried a third-party author identifier; that identifier has been removed from the current tree. These files are not claimed as original personal code.

The same `uart_routines.c` also appears in [fpga-uart-hardware-lab](https://github.com/dwy1027/fpga-uart-hardware-lab) under `ihs/additional_routines/`. That sibling repository also contains UART Verilog, a testbench, and a related Qsys file. Combining the two archives is a portfolio-level change and is not done in this repository.

## Technology

- Intel / Altera Quartus II and Platform Designer (Qsys), with 13.0-era IP versions recorded in the Qsys file
- Nios II (`altera_nios2_qsys`)
- Cyclone II `EP2C5AT144A7`
- Custom Avalon UART (`uart_rs232_avalon`)
- C, using the Nios II HAL

## Build and run

A compatible Quartus / Platform Designer install and a Nios II BSP are required. This tree cannot be built by itself.

To reconstruct a working flow from a complete lab archive:

1. Open or recreate the Quartus project named in the Qsys file (`nios_uart_avalon_sw.qpf`).
2. Add the custom UART HDL. This repository does not include that RTL; the sibling lab repository stores it under `ihs/UART_AVALON_PROBLEMES/`.
3. Open `coursework/niosii_system.qsys` in Platform Designer, generate the system, and compile the Quartus project.
4. Create a Nios II BSP and application that include `uart_routines.c` / `uart_routines.h`, then download the hardware and software images to the board.

Generated HDL, pin assignments, the Quartus project, the BSP, and application sources are omitted here. Hardware execution has not been re-verified from this snapshot.

## Status

Unfinished / incomplete coursework snapshot.

Present: Qsys system description and UART register helper sources.

Missing: Quartus project files, UART RTL, generated HDL, Nios II BSP, application `main`, and a recorded hardware or simulation run for this repository.

The include guard in `uart_routines.h` previously closed before the header contents; that guard is corrected in the current tree. No other functional changes were made to the helper logic.

## License

No license file is included. The repository is course material and contains third-party UART helper sources, so an MIT license is not added.

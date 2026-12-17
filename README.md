# Learning STM32

A beginner-friendly STM32F103 firmware project built with STM32CubeMX, STM32 HAL, CMake, and the GNU Arm Embedded Toolchain. The current example initializes the board and toggles the on-board LED every second.

## Overview

**Learning-STM32** demonstrates a generated CMake-based firmware workflow for the ST NUCLEO-F103RB development board. It includes the application code, startup files, STM32F1 HAL drivers, CMSIS headers, linker script, and an STM32CubeMX project configuration.

The firmware currently:

- Runs on an STM32F103RB Cortex-M3 MCU
- Configures the system clock to 64 MHz
- Initializes the STM32F1xx HAL
- Initializes GPIO and USART2
- Toggles the on-board LED connected to **PA5** every 1,000 ms
- Uses 115200 baud for the configured USART2 interface

> The README describes the state of the repository at its latest commit. The configured `PC13` button and USART2 interface are not yet used by the application loop.

## Hardware

- ST NUCLEO-F103RB board
- STM32F103RBT6 MCU
- Cortex-M3 processor
- 64 MHz system clock
- USB-ST-Link debugger/programmer on the board

## Pin Configuration

| Signal | MCU pin | CubeMX label | Configuration |
|---|---:|---|---|
| On-board LED | PA5 | `MYLED` | Push-pull output |
| User button | PC13 | `MYBUTTON` | Digital input, no pull resistor |
| USART2 TX | PA2 | `USART_TX` | Alternate function, 115200 baud |
| USART2 RX | PA3 | `USART_RX` | Alternate function, 115200 baud |
| SWDIO | PA13 | `TMS` | Serial Wire debug |
| SWCLK | PA14 | `TCK` | Serial Wire debug |

The board configuration is also available in [`neucleo_LED.ioc`](neucleo_LED.ioc).

## Firmware Entry Point

The application starts in [`Core/Src/main.c`](Core/Src/main.c):

```c
while (1)
{
    HAL_GPIO_TogglePin(GPIOA, GPIO_PIN_5);
    HAL_Delay(1000);
}
```

This toggles PA5 once per second. `HAL_Delay` uses a blocking delay and is suitable for this introductory example. It should be replaced by timers or an RTOS scheduling mechanism for event-driven or concurrent firmware.

## Repository Structure

```text
.
├── Core/
│   ├── Inc/                  # Application and HAL configuration headers
│   └── Src/                  # Application, startup support, and interrupt sources
├── Drivers/
│   ├── CMSIS/                # ARM CMSIS and STM32F1 device definitions
│   └── STM32F1xx_HAL_Driver/ # STM32 HAL implementation
├── cmake/
│   ├── gcc-arm-none-eabi.cmake
│   ├── starm-clang.cmake
│   └── stm32cubemx/          # Generated CubeMX CMake source configuration
├── .vscode/settings.json     # VS Code CMake integration settings
├── CMakeLists.txt            # Top-level CMake project
├── CMakePresets.json         # Debug and Release build presets
├── STM32F103xx_FLASH.ld      # Flash and SRAM linker script
├── startup_stm32f103xb.s     # Cortex-M startup assembly
└── neucleo_LED.ioc           # STM32CubeMX board configuration
```

## Prerequisites

Install the following tools before building:

- CMake 3.22 or newer
- Ninja
- GNU Arm Embedded Toolchain (`arm-none-eabi-gcc`, `arm-none-eabi-g++`, `arm-none-eabi-size`, `arm-none-eabi-objcopy`)
- An STM32 programmer/debugger such as the on-board ST-Link
- Optional: STM32CubeMX 6.19 or newer for changing pin and peripheral configuration
- Optional: STM32CubeProgrammer or OpenOCD for flashing

Verify that the Arm compiler is available:

```bash
arm-none-eabi-gcc --version
cmake --version
ninja --version
```

## Build

From the repository root:

```bash
cmake --preset Debug
cmake --build --preset Debug
```

For an optimized release build:

```bash
cmake --preset Release
cmake --build --preset Release
```

Build outputs are placed in:

```text
build/Debug/
build/Release/
```

The primary firmware image is:

```text
build/Debug/neucleo_LED.elf
```

Other output formats can be generated with `arm-none-eabi-objcopy`:

```bash
arm-none-eabi-objcopy -O ihex build/Debug/neucleo_LED.elf neucleo_LED.hex
arm-none-eabi-objcopy -O binary build/Debug/neucleo_LED.elf neucleo_LED.bin
```

## Flash the Board

### STM32CubeProgrammer

Connect the NUCLEO-F103RB over USB and run:

```bash
STM32_Programmer_CLI -c port=SWD -w build/Debug/neucleo_LED.elf -v -rst
```

Alternatively, open the ELF or generated HEX/BIN file in STM32CubeProgrammer and select the ST-LINK probe.

### OpenOCD

If OpenOCD is installed and the board configuration file is available:

```bash
openocd -f board/st_nucleo_f103rb.cfg \
  -c "program build/Debug/neucleo_LED.elf verify reset exit"
```

## STM32CubeMX Workflow

Open `neucleo_LED.ioc` in STM32CubeMX. After changing the configuration:

1. Keep the CMake project type selected.
2. Generate the code into the existing project directories.
3. Review generated changes, especially files in `Core` and `cmake/stm32cubemx`.
4. Rebuild with the CMake preset commands above.

CubeMX-generated files contain dedicated `USER CODE` regions. Add project-specific application logic inside those regions when possible to preserve changes during later code regeneration.

## Clean the Build

```bash
cmake --build --preset Debug --target clean
```

To remove all generated preset build directories:

```bash
rm -rf build
```

## Development Notes

- The project uses C11 for application code.
- The executable targets the Cortex-M3 core with `-mcpu=cortex-m3`.
- Debug builds compile with `-O0 -g3`; Release builds use `-Os` with the GNU Arm toolchain.
- The linker script defines the STM32F103RB Flash and SRAM memory layout.
- Firmware artifacts, build directories, and CMake caches are excluded by `.gitignore`.

## Contributing

Contributions are welcome. Useful additions include:

- Button polling or interrupt examples
- USART send/receive examples
- PWM and timer demonstrations
- ADC and DMA examples
- I2C or SPI peripheral examples
- Unit-testable hardware abstraction improvements

Before submitting a change, build it for both Debug and Release presets and verify it on real hardware when applicable.

## License

No project license file is currently included. The STM32 HAL/CMSIS components remain subject to their respective STM32 software licenses and copyright notices. Add a license to this repository before reusing or distributing the project in a way that requires explicit project-level licensing terms.

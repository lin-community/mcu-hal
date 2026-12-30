# mcu-hal

English | [简体中文](README.zh-CN.md)

Pure-Lin, zero-GC (`@NoGC`), bare-metal (`bare = true`) MCU & Board Hardware Abstraction Layer (HAL) for the [Lin](https://github.com/linlang-dev/lin) programming language.

Zero external dependencies, zero FFI (`[pure]`), zero `std` imports in library code, and verified cross-compilation to `thumbv7em-none` (ARM Cortex-M) and `riscv32-none` (RISC-V 32) ELF/BIN/HEX firmware images. Requires Lin `>=0.22.0` (`0.2.5` clears `WARN005` diagnostics).

## Features

- **Core HAL Traits & Types (`src/hal.lin`)**:
  - Value types: `PinState` (`Low`, `High`), `PinMode` (`Input`, `InputPullUp`, `InputPullDown`, `OutputPushPull`, `OutputOpenDrain`, `Alternate(U8)`), `HalError` (`Timeout`, `BusError`, `Nack`, `Overrun`, `InvalidConfig`, `InvalidPin`).
  - Portable traits: `OutputPin`, `InputPin`, `SerialTx`, `SerialRx`, `SpiBus`, `I2cBus`, `PwmChannel`, `DelayUs`.
  - Volatile register wrapper: `Reg32` (`base + offset`) backed by `core.mmio.Reg32` with `Read`, `Write`, `SetBits`, `ClearBits`, `ModifyBits`, `ReadField`, `WriteField`, `TestBits`, `WaitBitsSet`, `WaitBitsClear`, and `FromPtr` for host mock-memory unit testing.
  - Reusable register descriptors: `RegDesc` (`offset` relative to any peripheral base) and `RegField` (`offset`, `shift`, `width`) with `Mask`/`Read`/`Write`; UART drivers expose `*Desc()` and bitfield helpers used by `Init` and validated in host tests.
  - Zero-GC generic helpers: `SerialWriteSlice`, `SerialWriteStr`, `SerialWritePtr`, `PulseOutput`, `SetPwmPercent`, `SpinDelay`.
- **STM32F4 Driver (`src/stm32f4.lin`, `src/stm32f4_uart.lin`, `src/stm32f4_timer.lin`, ARM Cortex-M4, RM0368 / RM0090)**:
  - `Stm32f4Rcc` (`0x40023800`: `AHB1ENR` / `APB1ENR` / `APB2ENR`).
  - `Stm32f4Pin` (`GPIOA`–`GPIOH`, `0x40020000 + 0x400 * port`: `MODER` / `OTYPER` / `OSPEEDR` / `PUPDR` / `IDR` / `ODR` / `BSRR` / `AFRL` / `AFRH`).
  - `Stm32f4Usart` (`USART1` / `USART2` / `USART6` with `BRR` baud calculation, `SR` / `DR` / `CR1` / `CR2` / `CR3`; `Init` uses `RegField` descriptors for `CR1` (`UE`/`TE`/`RE`/`M`/`PCE`/`OVER8`) and clears `CR2.STOP[13:12]` per RM0368/RM0090 Section 19.6.4).
  - `Stm32f4PwmChannel` (`TIM2`–`TIM5` with automatic `PSC`/`ARR` timing calculation and `CCR1`–`CCR4`).
  - `Stm32f4SysTick` (`0xE000E010`: `CSR` / `RVR` / `CVR`).
- **ESP32-C3 Driver (`src/esp32c3.lin`, `src/esp32c3_uart.lin`, `src/esp32c3_timg.lin`, RISC-V 32IMC)**:
  - `Esp32c3Pin` (`GPIO` `0x60004000`: `OUT` / `OUT_W1TS` / `OUT_W1TC` / `ENABLE` / `ENABLE_W1TS` / `ENABLE_W1TC` / `IN`, plus `IO_MUX` `0x60009000`).
  - `Esp32c3Uart` (`UART0` `0x60000000` / `UART1` `0x60010000`: `FIFO` / `STATUS` / `CLKDIV` fractional divider / `CONF0` / `ID`; `Init` uses `RegDesc`/`RegField` helpers for `CLKDIV`, `CONF0` frame fields, and `ID.REG_UPDATE`; `UART_ID` is at offset `0x80` and `UART_DATE` at `0x7C` per ESP32-C3 TRM Section 25.6 / ESP-IDF `soc/esp32c3/include/soc/uart_reg.h`).
  - `Esp32c3Timg` (`TIMG0` `0x6001F000` / `TIMG1` `0x60020000`: 54-bit Timer0 & MWDT watchdog disable/feed).
- **RP2040 Driver (`src/rp2040.lin`, `src/rp2040_uart.lin`, `src/rp2040_pwm.lin`, ARM Cortex-M0+ / Raspberry Pi Pico)**:
  - `Rp2040Resets` (`0x4000C000`: `RESET` / `RESET_DONE`).
  - `Rp2040Pin` (`SIO` `0xD0000000` atomic `SET`/`CLR`/`XOR` + `IO_BANK0` `0x40014000` `GPIOx_CTRL` `FUNCSEL`).
  - `Rp2040Uart` (PL011 `UART0` `0x40034000` / `UART1` `0x40038000`: `DR` / `FR` / `IBRD` / `FBRD` / `LCR_H` / `CR`; `Init` uses `RegDesc`/`RegField` helpers for `IBRD`/`FBRD`, `LCR_H` parity/WLEN/FEN fields, and `CR` enable bits).
  - `Rp2040PwmChannel` (`PWM` `0x40050000`: 8 slices, 8.4 fractional clock divider, dual-channel `CC`).
- **Board Presets (`src/boards.lin`)**:
  - `Stm32f4BlackPill` (STM32F411CEU6, 100 MHz, `PC13` LED, `USART1`/`2`, `I2C1`, `SPI1`).
  - `Esp32c3SuperMini` (ESP32-C3, 160 MHz, `GPIO8` LED, `UART0`, `I2C`, `SPI`, `TIMG0`).
  - `RaspberryPiPico` (RP2040, 125 MHz, `GPIO25` LED & PWM slice 4B, `UART0`, `I2C0`, `SPI0`, `RESETS`).

## Installation

Add `mcu-hal` to your bare-metal `lin.toml` (using an identifier alias since the package name contains a hyphen):

```toml
[package]
name = "my-firmware"
version = "0.1.0"
entry = "src"
bare = true

[dependencies]
hal = { pkg = "lin-community/mcu-hal", version = "0.2.6" }
```

Requires Lin `>=0.22.0`.

## Usage (Bare-Metal)

```lin
@file:NoGC

import core.arch
import hal

@PanicHandler
pub fun OnPanic(msg: String) {
	_ = msg
	for true {
		arch.SpinHint()
	}
}

pub fun Main() -> I64 {
	// STM32F4 Black Pill blink + UART1 banner
	let rcc = hal.Stm32f4BlackPill.Rcc()
	rcc.EnableGpioClock(.PortC)
	rcc.EnableUsart1Clock()

	var led = hal.Stm32f4BlackPill.LedPin()
	_ = led.Configure(.OutputPushPull)

	var uart = hal.Stm32f4BlackPill.Uart1()
	_ = uart.Init(hal.Stm32f4BlackPill.APB2_HZ, 115200u32)
	_ = hal.SerialWriteStr(var uart, "Hello from Lin mcu-hal!\r\n")

	var delay = hal.SpinDelay.FromClock(hal.Stm32f4BlackPill.SYSCLK_HZ, 4u32)
	for true {
		_ = hal.PulseOutput(var led, var delay, 500000u32)
		delay.DelayMs(500u32)
	}
	0
}
```

Build firmware images with:

```bash
lin build --bare --target thumbv7em-none
lin build --bare --target riscv32-none
```

### ESP32-C3 `UART_CONF0` 8N1 Field Basis

`UART_CONF0` at offset `0x20` follows the ESP32-C3 TRM Section 25.6 / ESP-IDF `soc/esp32c3/include/soc/uart_reg.h` layout: `PARITY` = bit 0, `PARITY_EN` = bit 1, `BIT_NUM[3:2]` (3 = 8 data bits), `STOP_BIT_NUM[5:4]` (1 = 1 stop bit), `TXD_BRK` = bit 8, and `IRDA_*` controls = bits `[16:9]`. Therefore 8N1 is `BIT_NUM = 3` (`0x0C`) OR `STOP_BIT_NUM = 1` (`0x10`) = `0x1C`, and `Init` updates only the frame mask `0x3F` so unrelated control bits such as `MEM_CLK_EN` (bit 28) or `LOOPBACK` (bit 14) are preserved. The register layout was cross-checked against ESP-IDF v4.4-v5.3 `uart_reg.h` and the v5.3 ESP32-C3 `uart_ll.h` / `uart_types.h` stop-bit encoding (`1` = 1 stop bit); hardware verification is still recommended before production use.

## Safety & Breaking Changes (`0.2.0`)

Starting in `0.2.0`, `mcu-hal` removes file-level `@file:Unsafe` and marks raw-address / raw-pointer operations as `pub unsafe fun` so callers must explicitly wrap them in `unsafe { ... }` blocks:

- Volatile register accessors on `Reg32`, `RegDesc`, and `RegField` (`Read`, `Write`, `SetBits`, `ClearBits`, `ModifyBits`, `ReadField`, `WriteField`, `TestBits`, `AnyBits`, `WaitBitsSet`, `WaitBitsClear`).
- Raw-pointer bus helpers: `SerialWritePtr`, `SpiBus.TransferInPlace`, `I2cBus.Read`, and `I2cBus.WriteRead`.
- Arbitrary base-address peripheral constructors: `FromBase`, `FromBases`, `FromAllBases`, and `WithPadsBase` across `Stm32f4*`, `Esp32c3*`, and `Rp2040*` drivers (fixed hardware board presets in `src/boards.lin` remain safe to construct).

## Host Testing (Mock MMIO)

Every peripheral driver exposes an `unsafe` `.FromBase(addr)` / `.FromBases(...)` constructor so registers can be mapped onto host memory buffers via `fixed (...)` and unit-tested without physical hardware:

```bash
lin fmt --check
lin check --deny-warnings
lin test --no-cache
```

## Benchmarks

Measured back-to-back with `lin bench --opt speed --samples 5 --time 200ms .` on `aarch64-macos` (`Lin 0.22.0-rc.1`):

| Benchmark | `0.2.5` Baseline | `0.2.6` Optimized | Speedup | B/op | allocs/op |
| :--- | ---: | ---: | ---: | ---: | ---: |
| `BenchMockGpioToggle` | `77.1 ns` | **`46.0 ns`** | **1.68×** | `0 B` | `0` |
| `BenchMockReg32Bitfield` | `26.9 ns` | **`23.6 ns`** | **1.14×** | `0 B` | `0` |
| `BenchBaudAndClkDivCalcs` | `18.8 ns` | **`18.7 ns`** | parity | `0 B` | `0` |
| `BenchPwmTimingCalcs` | `16.1 ns` | **`16.2 ns`** | parity | `0 B` | `0` |

## License

Apache-2.0 — see [LICENSE](LICENSE).

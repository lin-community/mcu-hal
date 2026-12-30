# mcu-hal

[English](README.md) | **简体中文**

面向 [Lin](https://github.com/linlang-dev/lin) 编程语言的纯 Lin、零 GC（`@NoGC`）、裸机（`bare = true`）MCU 与开发板硬件抽象层（HAL）。

零外部依赖、零 FFI（`[pure]`）、库代码中零 `std` 导入，并已验证可交叉编译生成 `thumbv7em-none`（ARM Cortex-M）与 `riscv32-none`（RISC-V 32）的 ELF/BIN/HEX 固件镜像。要求 Lin `>=0.22.0`（`0.2.5` 已清零 `WARN005` 告警）。

## 功能特性

- **核心 HAL Trait 与类型（`src/hal.lin`）**：
  - 值类型：`PinState`（`Low`、`High`）、`PinMode`（`Input`、`InputPullUp`、`InputPullDown`、`OutputPushPull`、`OutputOpenDrain`、`Alternate(U8)`）、`HalError`（`Timeout`、`BusError`、`Nack`、`Overrun`、`InvalidConfig`、`InvalidPin`）。
  - 可移植 Trait：`OutputPin`、`InputPin`、`SerialTx`、`SerialRx`、`SpiBus`、`I2cBus`、`PwmChannel`、`DelayUs`。
  - Volatile 寄存器封装：`Reg32`（`base + offset`）基于 `core.mmio.Reg32` 实现，提供 `Read`、`Write`、`SetBits`、`ClearBits`、`ModifyBits`、`ReadField`、`WriteField`、`TestBits`、`WaitBitsSet`、`WaitBitsClear`，并提供 `FromPtr` 以支持宿主机模拟内存单元测试。
  - 可复用寄存器描述符：`RegDesc`（相对于任意外设基址的 `offset`）与 `RegField`（`offset`、`shift`、`width`）配合 `Mask`/`Read`/`Write`；UART 驱动暴露 `*Desc()` 与位域辅助函数，在 `Init` 中使用并在宿主机测试中验证。
  - 零 GC 泛型辅助函数：`SerialWriteSlice`、`SerialWriteStr`、`SerialWritePtr`、`PulseOutput`、`SetPwmPercent`、`SpinDelay`。
- **STM32F4 驱动（`src/stm32f4.lin`、`src/stm32f4_uart.lin`、`src/stm32f4_timer.lin`，ARM Cortex-M4，RM0368 / RM0090）**：
  - `Stm32f4Rcc`（`0x40023800`：`AHB1ENR` / `APB1ENR` / `APB2ENR`）。
  - `Stm32f4Pin`（`GPIOA`–`GPIOH`，`0x40020000 + 0x400 * port`：`MODER` / `OTYPER` / `OSPEEDR` / `PUPDR` / `IDR` / `ODR` / `BSRR` / `AFRL` / `AFRH`）。
  - `Stm32f4Usart`（`USART1` / `USART2` / `USART6`，支持 `BRR` 波特率计算，`SR` / `DR` / `CR1` / `CR2` / `CR3`；`Init` 使用 `RegField` 描述符配置 `CR1`（`UE`/`TE`/`RE`/`M`/`PCE`/`OVER8`）并按 RM0368/RM0090 第 19.6.4 节清除 `CR2.STOP[13:12]`）。
  - `Stm32f4PwmChannel`（`TIM2`–`TIM5`，自动计算 `PSC`/`ARR` 时序并配置 `CCR1`–`CCR4`）。
  - `Stm32f4SysTick`（`0xE000E010`：`CSR` / `RVR` / `CVR`）。
- **ESP32-C3 驱动（`src/esp32c3.lin`、`src/esp32c3_uart.lin`、`src/esp32c3_timg.lin`，RISC-V 32IMC）**：
  - `Esp32c3Pin`（`GPIO` `0x60004000`：`OUT` / `OUT_W1TS` / `OUT_W1TC` / `ENABLE` / `ENABLE_W1TS` / `ENABLE_W1TC` / `IN`，以及 `IO_MUX` `0x60009000`）。
  - `Esp32c3Uart`（`UART0` `0x60000000` / `UART1` `0x60010000`：`FIFO` / `STATUS` / `CLKDIV` 分数分频器 / `CONF0` / `ID`；`Init` 使用 `RegDesc`/`RegField` 辅助函数配置 `CLKDIV`、`CONF0` 帧格式位域与 `ID.REG_UPDATE`；按 ESP32-C3 TRM 第 25.6 节与 ESP-IDF `soc/esp32c3/include/soc/uart_reg.h`，`UART_ID` 位于偏移 `0x80`，`UART_DATE` 位于偏移 `0x7C`）。
  - `Esp32c3Timg`（`TIMG0` `0x6001F000` / `TIMG1` `0x60020000`：54 位 Timer0 与 MWDT 看门狗关闭/喂狗）。
- **RP2040 驱动（`src/rp2040.lin`、`src/rp2040_uart.lin`、`src/rp2040_pwm.lin`，ARM Cortex-M0+ / Raspberry Pi Pico）**：
  - `Rp2040Resets`（`0x4000C000`：`RESET` / `RESET_DONE`）。
  - `Rp2040Pin`（`SIO` `0xD0000000` 原子 `SET`/`CLR`/`XOR` + `IO_BANK0` `0x40014000` `GPIOx_CTRL` `FUNCSEL`）。
  - `Rp2040Uart`（PL011 `UART0` `0x40034000` / `UART1` `0x40038000`：`DR` / `FR` / `IBRD` / `FBRD` / `LCR_H` / `CR`；`Init` 使用 `RegDesc`/`RegField` 辅助函数配置 `IBRD`/`FBRD`、`LCR_H` 校验/WLEN/FEN 位域与 `CR` 使能位）。
  - `Rp2040PwmChannel`（`PWM` `0x40050000`：8 个 slice，8.4 分数时钟分频，双通道 `CC`）。
- **开发板预设（`src/boards.lin`）**：
  - `Stm32f4BlackPill`（STM32F411CEU6，100 MHz，`PC13` LED，`USART1`/`2`，`I2C1`，`SPI1`）。
  - `Esp32c3SuperMini`（ESP32-C3，160 MHz，`GPIO8` LED，`UART0`，`I2C`，`SPI`，`TIMG0`）。
  - `RaspberryPiPico`（RP2040，125 MHz，`GPIO25` LED 与 PWM slice 4B，`UART0`，`I2C0`，`SPI0`，`RESETS`）。

## 安装

将 `mcu-hal` 添加到你的裸机 `lin.toml`（由于包名包含连字符，使用合法标识符别名）：

```toml
[package]
name = "my-firmware"
entry = "src"
bare = true

[dependencies]
hal = { pkg = "lin-community/mcu-hal", version = "0.2.6" }
```

要求 Lin `>=0.22.0`。

## 使用示例（裸机）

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
	// STM32F4 Black Pill 点灯 + UART1 横幅输出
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

使用以下命令构建固件镜像：

```bash
lin build --bare --target thumbv7em-none
lin build --bare --target riscv32-none
```

### ESP32-C3 `UART_CONF0` 8N1 位域依据

偏移 `0x20` 处的 `UART_CONF0` 遵循 ESP32-C3 TRM 第 25.6 节与 ESP-IDF `soc/esp32c3/include/soc/uart_reg.h` 布局：`PARITY` = bit 0，`PARITY_EN` = bit 1，`BIT_NUM[3:2]`（3 = 8 位数据位），`STOP_BIT_NUM[5:4]`（1 = 1 位停止位），`TXD_BRK` = bit 8，以及 `IRDA_*` 控制位 = bits `[16:9]`。因此 8N1 为 `BIT_NUM = 3`（`0x0C`）OR `STOP_BIT_NUM = 1`（`0x10`）= `0x1C`，`Init` 仅更新帧掩码 `0x3F`，以保留 `MEM_CLK_EN`（bit 28）或 `LOOPBACK`（bit 14）等无关控制位。寄存器布局已与 ESP-IDF 的 `uart_reg.h` 及 ESP32-C3 `uart_ll.h` / `uart_types.h` 停止位编码（`1` = 1 位停止位）交叉核对；投产前仍建议进行硬件实测验证。

## 安全性与破坏性变更

当前库已移除文件级 `@file:Unsafe`，并将原始地址 / 裸指针操作标记为 `pub unsafe fun`，调用方必须显式使用 `unsafe { ... }` 块包裹：

- `Reg32`、`RegDesc` 与 `RegField` 上的 volatile 寄存器访问器（`Read`、`Write`、`SetBits`、`ClearBits`、`ModifyBits`、`ReadField`、`WriteField`、`TestBits`、`AnyBits`、`WaitBitsSet`、`WaitBitsClear`）。
- 裸指针总线辅助函数：`SerialWritePtr`、`SpiBus.TransferInPlace`、`I2cBus.Read` 与 `I2cBus.WriteRead`。
- `Stm32f4*`、`Esp32c3*` 与 `Rp2040*` 驱动中接受任意基址的外设构造函数：`FromBase`、`FromBases`、`FromAllBases` 与 `WithPadsBase`（`src/boards.lin` 中固定硬件开发板预设仍可安全构造）。

## 宿主机测试（模拟 MMIO）

每个外设驱动均提供 `unsafe` 的 `.FromBase(addr)` / `.FromBases(...)` 构造函数，可通过 `fixed (...)` 将寄存器映射到宿主机内存缓冲区，在无物理硬件的条件下完成单元测试：

```bash
lin fmt --check
lin check --deny-warnings
lin test --no-cache
```

## 基准测试

在 `aarch64-macos`（`Lin 0.22.0-rc.1`）下使用 `lin bench --opt speed --samples 5 --time 200ms .` 背靠背实测：

| Benchmark | `0.2.5` 基线 | `0.2.6` 优化后 | 加速比 | B/op | allocs/op |
| :--- | ---: | ---: | ---: | ---: | ---: |
| `BenchMockGpioToggle` | `77.1 ns` | **`46.0 ns`** | **1.68×** | `0 B` | `0` |
| `BenchMockReg32Bitfield` | `26.9 ns` | **`23.6 ns`** | **1.14×** | `0 B` | `0` |
| `BenchBaudAndClkDivCalcs` | `18.8 ns` | **`18.7 ns`** | 持平 | `0 B` | `0` |
| `BenchPwmTimingCalcs` | `16.1 ns` | **`16.2 ns`** | 持平 | `0 B` | `0` |

## 许可证

Apache-2.0 — 详见 [LICENSE](LICENSE)。

## How it works

This is a host-controlled four-switch buck-boost power supply controller. A host MCU runs the voltage and current control loops and writes two duty commands over SPI. The chip generates the four gate commands with programmable dead time. Reset keeps gate drive disabled. The 50 MHz input clock gives a 200 kHz PWM carrier with the default period of 250 clocks.

An ADC124S101-compatible external ADC supplies 12-bit voltage and current samples at channel addresses 0 and 1 (pins IN1 and IN2 on the TI ADC124S101). The chip uses this pair for its digital voltage and current limits. It also has an independent 8-bit successive-approximation ADC (SAR). Its input is `ua[0]`. The second analog pin, `ua[1]`, is wired to the analog input switch and remains unselected. Current protection requires the external current measurement or the dedicated hardware overcurrent input.

The SAR samples with its clock high and converts while its clock is low (320 ns with reset settings). An on-chip reference derives approximately 1.19 V from the 1.8 V supply. The SAR_V register reports an unsigned code increasing with voltage. The register retains its previous value until a conversion completes. Check the SAR-valid output to distinguish a fresh result from a held value.

The ADC core and sample-clock circuit are derived from Carsten Wulff’s Apache-2.0 [tt06-sar project](https://github.com/wulffern/tt06-sar/tree/b4ed33a).

## How to test

This signal-level bring-up test keeps the external gate driver and power stage disconnected. Connect a 50 MHz project clock, host SPI and a logic analyzer. The dedicated SPI signals are `ui[0]` SCLK, `ui[1]` CS_N, `ui[2]` MOSI and `uo[0]` MISO. All eight `uio` pins are chip outputs. Connect probes as inputs.

1. Select the tile, hold reset low and idle CS_N high and SCLK low. Drive `ui[4]` (OCP_N) and `ui[6]` (HW_KILL_N) high. Drive `ui[5]` and `ui[7]` low. Release reset synchronously with the project clock. Leave CTRL.enable clear for the entire test. Gate commands `uo[4:1]` should stay low. Probe the four commands directly. The `uio[7]` pin mirrors CTRL.enable. Reset, tile selection, the raw fault inputs and latched faults can independently suppress switching.
2. Use SPI mode 0 at 5 MHz, MSB first, with CS_N low for one 24-clock frame and high for at least four project clocks between frames. For a read, transmit `0x80 | address` followed by two zero bytes. The last two received bytes give the register value, high byte first. For a write, transmit the 7-bit address followed by the 16-bit value. One read of ID with bytes `80 00 00` should return `26 01` in the last two bytes.
3. Read CTRL and RAW_IN. After reset CTRL is `0x0020` (dithering on, drive disabled). With the inputs above RAW_IN is `0x0006`. Pull HW_KILL_N low for at least three project clocks and hold it there while reading STATUS. Bit 4 should set and `uo[7]` should go low. Restore HW_KILL_N high, allow synchronization, then write `03 00 10` to clear bit 4. With all other faults absent, STATUS reads zero and `uo[7]` returns high.
4. Apply a known DC voltage, initially 0.80 V, to `ua[0]` through a 1 kΩ series resistor. Probe the SAR clock (`uio[1]`) and valid pulses (`uio[3]`). After a valid pulse, read SAR_V at `0x1F`. The nominal simulated value at 0.80 V is about 92. Increase the input in 0.10 V steps within 0.70–1.45 V. The expected slope is roughly nine codes per step. The conversion is voltage-only. Changes at `ua[1]` should leave SAR_V unchanged.
5. Feed stationary codes from a serial ADC emulator. Use `0x456` for voltage and `0xABC` for current. Probe the external chip select (`uo[6]`) and clock (`uo[5]`). Each frame contains 32 clock cycles. If the controller resets while the ADC stays powered, discard the first complete frame. Its voltage slot can still contain a current sample from the channel selected before reset. Use the second frame or a later one. After a frame-complete pulse at `uio[6]`, read EXT_V and EXT_I. Expect `0x0456` and `0x0ABC`. Drive the emulator data line low for two subsequent complete frames and repeat the reads. Both values should be zero and the frame-complete pulses should continue. Check data as well as the pulse when diagnosing the sensor. Dynamic inputs can change between two host reads.

| Register group | Addresses and purpose |
|---|---|
| Identification and control | `0x00` ID, `0x02` CTRL, `0x03` STATUS (write one to clear), `0x04` LOCK |
| Switching | `0x08` PWM_PERIOD, `0x09` DUTY_BUCK, `0x0A` DUTY_BOOST, `0x0B` DEADTIME, `0x0D` WDOG_MAX |
| Protection thresholds | `0x19` overvoltage, `0x1A` undervoltage, `0x1B` overcurrent, based on external ADC codes |
| Sampling and observation | `0x1C` ADC_CFG, `0x1F` SAR_V, `0x21` EXT_V, `0x22` EXT_I, `0x24` RAW_IN |

## External hardware

Use a host MCU, compatible external ADC or emulator, and suitable voltage and current sensing. For SAR characterization use a known input referenced to analog ground. The intended normal range at `ua[0]` is about 0.70–1.45 V with source impedance of 50 kΩ or less. A divider to ground alone cannot produce 0.70 V from a zero-volt output. A board that uses the SAR during startup needs a characterized input bias or another source of low-voltage feedback. The unused `ua[1]` pin may be left open or tied to ground through 10 kΩ.

Powered operation additionally requires the external gate driver, switching stage and board fault circuitry. The chip outputs logic-level commands for the driver.

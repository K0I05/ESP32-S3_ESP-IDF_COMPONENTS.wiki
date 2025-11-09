# MAX30105 Sensor Driver (`max30105.h`)

Documentation for the ESP-IDF MAX30105 sensor driver as defined in [`max30105.h`](https://github.com/K0I05/ESP32-S3_ESP-IDF_COMPONENTS/blob/abe79e3e36b81b1620f355af8c346d16a378e072/components/peripherals/i2c/esp_max30105/include/max30105.h).

---

## Overview

This component provides an ESP-IDF compatible driver for the MAX30105 optical sensor (Maxim Integrated), supporting I2C communication. The device can be configured for multiple LED modes and supports high-level APIs for reading particle counts, managing FIFO buffers, setting LED pulse amplitudes, and controlling interrupts.

- **Supported Device:** MAX30105 (optical particle, proximity, and ambient sensor)
- **Platform:** ESP-IDF (ESP32-S3)
- **Protocol:** I2C

---

## License

MIT License  
Copyright (c) 2024 Eric Gionet  
See LICENSE for details.

---

## Features

- Multi-channel optical sensing (Red, IR, Green)
- FIFO buffer management and sample averaging
- Adjustable control modes, ADC resolution, sample rate, LED pulse width
- LED pulse amplitude and slot configuration
- Die temperature readings
- Multiple hardware interrupts (data ready, proximity, FIFO full, temperature, ambient light cancellation overflow)
- Power management (enable/disable power, interrupts, rollover)
- Firmware version functions

---

## Quick Usage Example

```c
#include "max30105.h"

max30105_config_t config = MAX30105_CONFIG_DEFAULT;
max30105_handle_t sensor;
esp_err_t ret = max30105_init(master_bus, &config, &sensor);
if (ret == ESP_OK) {
    max30105_adc_channels_count_data_t data;
    max30105_get_optical_counts(sensor, &data);
    // data.red_count, data.ir_count, data.green_count contain samples
}
```

---

## Macros

- `MAX30105_CONFIG_DEFAULT`  
- `MAX30105_PARTICLE_CONFIG_DEFAULT`  
- `MAX30105_PRESENCE_CONFIG_DEFAULT`  

These macros provide fast initialization for typical scenarios (particle-sensing, presence, multi-LED modes).

---

## Constants

| Name                         | Value      | Description                              |
|------------------------------|------------|------------------------------------------|
| I2C_MAX30105_DEV_CLK_SPD     | 100000     | I2C SCL frequency (Hz)                   |
| I2C_MAX30105_DEV_ADDR        | 0x57       | Device I2C address                       |
| I2C_MAX30105_BUFFER_SIZE     | 384        | Internal buffer size (samples × bytes)   |
| MAX30105_CH_SMP_MAX          | 32         | Max samples per channel                  |
| MAX30105_CH_SMP_SIZE         | 10         | Sample storage size per channel          |

---

## Enumerations

- **FIFO Almost Full Values:**  
  - `MAX30105_FIFO_AFV_32SMP`, ... `MAX30105_FIFO_AFV_17SMP`

- **ADC Range Controls:**  
  - `MAX30105_ARC_7_81LSB_2048FS`, ... `MAX30105_ARC_62_5LSB_16384FS`

- **Sample Rate Controls:**  
  - `MAX30105_SRC_50SPS`, `MAX30105_SRC_100SPS`, ... `MAX30105_SRC_3200SPS`

- **LED Pulse Width Controls:**  
  - `MAX30105_LPWC_69US_15BITS`, ... `MAX30105_LPWC_411US_18BITS`

- **Control Modes:**  
  - `MAX30105_CM_RED_LED`, `MAX30105_CM_RED_IR_LED`, `MAX30105_CM_MULTI_LED`

- **Multi-LED Mode Slot Assignments:**  
  - `MAX30105_MLCM_DISABLED`, `MAX30105_MLCM_RED_LED1_PA`, `MAX30105_MLCM_IR_LED2_PA`, `MAX30105_MLCM_GREEN_LED3_PA`, etc.

- **LED Pulse Amplitude:**  
  - `MAX30105_LPA_0_0MA`, `MAX30105_LPA_0_2MA`, ... `MAX30105_LPA_50_0MA`

- **Sample Averages:**  
  - `MAX30105_SMP_AVG_1`, ... `MAX30105_SMP_AVG_32`

---

## Structures

### `max30105_config_t`

| Field             | Type                              | Description                            |
|-------------------|-----------------------------------|----------------------------------------|
| `i2c_address`     | `uint16_t`                        | Device I2C address                     |
| `i2c_clock_speed` | `uint32_t`                        | I2C SCL frequency (Hz)                 |
| `control_mode`    | `max30105_control_modes_t`        | LED control mode                       |
| ...               | ...                               | Many hardware configuration settings   |

### `max30105_adc_channels_count_data_t`

| Field             | Type         | Description                          |
|-------------------|--------------|--------------------------------------|
| `red_count`       | `uint32_t[]` | Red channel samples                  |
| `ir_count`        | `uint32_t[]` | Infrared channel samples             |
| `green_count`     | `uint32_t[]` | Green channel samples                |
| `number_of_samples` | `uint8_t`  | How many samples are present         |
| `control_mode`    | Enum         | Active mode                          |
| `overflow_count`  | `uint8_t`    | FIFO overflows                       |

### `max30105_irq_status_flags_t`

| Field             | Type      | Description                          |
|-------------------|-----------|--------------------------------------|
| `power_ready`     | `bool`    | Module powered-up                    |
| `proximity`       | `bool`    | Proximity event detected             |
| `alc_overflow`    | `bool`    | Ambient light cancellation overflow  |
| `data_ready`      | `bool`    | Data ready in FIFO                   |
| `fifo_almost_full`| `bool`    | FIFO nearly full                     |
| `temperature_ready`| `bool`   | Die temp available                   |

---

## API Reference

### Initialization & Removal

- `max30105_init(i2c_master_bus_handle_t, const max30105_config_t *, max30105_handle_t *)`
    - Initialize and configure sensor.
- `max30105_remove(max30105_handle_t)`
- `max30105_delete(max30105_handle_t)`

### Data Acquisition

- `max30105_get_optical_counts(max30105_handle_t, max30105_adc_channels_count_data_t *)`
    - Obtain samples for all channels (red/IR/green).
- Individual channel queries for FIFO buffer head/tail.

### FIFO & Interrupts

- FIFO samples available: `max30105_fifo_samples_available`
- FIFO sample check: `max30105_fifo_sampling_check`
- Advance FIFO: `max30105_fifo_next_sample`
- Interrupt status: `max30105_get_interrupt_status`
- Data/temperature status flags

### Temperature

- `max30105_get_temperature(max30105_handle_t, float *)`
    - Die temperature in Celsius.

### Configuration

- Read/set control mode:  
  `max30105_get_control_mode`, `max30105_set_control_mode`
- Read/set LED pulse amplitude:  
  `max30105_get_led_pulse_amplitude`, `max30105_set_led_pulse_amplitude`
- Read/set multi-LED slot mode:  
  `max30105_get_multi_led_mode`, `max30105_set_multi_led_mode`
- Read/set sample averaging, ADC resolution, sample rate, pulse width, FIFO threshold.

### Power, Interrupts, Rollover

- Power on/off:  
  `max30105_enable_power`, `max30105_disable_power`
- FIFO rollover:  
  `max30105_enable_fifo_rollover`, `max30105_disable_fifo_rollover`
- Interrupt enables/disables: ambient light, data-ready, FIFO full, proximity, temperature.

### Reset & Version

- `max30105_reset(max30105_handle_t)`
    - Soft-reset sensor

- Firmware functions:
  - `max30105_get_fw_version()`
  - `max30105_get_fw_version_number()`

---

## Dependencies

- `<esp_err.h>`
- `<driver/i2c_master.h>`
- `"type_utils.h"`

---

## References

- [MAX30105 Datasheet](https://www.maximintegrated.com/en/products/analog/sensors/MAX30105.html)
- ESP-IDF [I2C Master API documentation](https://docs.espressif.com/projects/esp-idf/en/latest/esp32s3/api-reference/peripherals/i2c.html)

---
# PCT2075 Sensor Driver (`pct2075.h`)

Documentation for the ESP-IDF PCT2075 sensor driver as implemented in [`pct2075.h`](https://github.com/K0I05/ESP32-S3_ESP-IDF_COMPONENTS/blob/abe79e3e36b81b1620f355af8c346d16a378e072/components/peripherals/i2c/esp_pct2075/include/pct2075.h).

---

## Overview

This component provides an ESP-IDF compatible driver for the PCT2075 digital temperature sensor (NXP), supporting configuration and control via I2C. The API provides mechanisms to measure temperature, configure interrupts, shutdown/wakeup the device, and set overtemperature/hysteresis set-points and other monitoring features.

- **Supported Device:** NXP PCT2075
- **Platform:** ESP-IDF (ESP32-S3)
- **Protocol:** I2C

---

## License

MIT License  
Copyright (c) 2024 Eric Gionet  
See LICENSE for details.

---

## Features

- Temperature measurement (°C)
- Configuration and querying of overtemperature and hysteresis set-points
- Sampling period management
- OS output polarity and operation mode control (comparator/interrupt)
- Fault queue settings for OS output event filtering
- Shutdown (low power)/wakeup controls
- Firmware version query functions

---

## Quick Usage Example

```c
#include "pct2075.h"

pct2075_config_t config = PCT2075_CONFIG_DEFAULT;
pct2075_handle_t sensor;
esp_err_t ret = pct2075_init(master_bus, &config, &sensor);
if (ret == ESP_OK) {
    float temp;
    pct2075_get_temperature(sensor, &temp);
    // temp is in °C
}
```

---

## Macros

- `PCT2075_CONFIG_DEFAULT`  
  Default configuration macro for PCT2075 usage:
  ```c
  #define PCT2075_CONFIG_DEFAULT { \
      .i2c_address     = I2C_PCT2075_DEV_ADDR, \
      .i2c_clock_speed = I2C_PCT2075_DEV_CLK_SPD \
  }
  ```

---

## Constants

| Name                      | Value      | Description                             |
|---------------------------|------------|-----------------------------------------|
| I2C_PCT2075_DEV_CLK_SPD   | 100000     | Default I2C SCL clock (Hz)              |
| I2C_PCT2075_DEV_ADDR      | 0x37       | Device I2C address                      |

---

## Enumerations

- **OS Output Polarity:**  
  - `PCT2075_OS_POL_ACTIVE_LOW` (default)
  - `PCT2075_OS_POL_ACTIVE_HIGH`

- **OS Operation Mode:**  
  - `PCT2075_OS_OP_MODE_COMPARATOR` (default)
  - `PCT2075_OS_OP_MODE_INTERRUPT`

- **Fault Queues:**  
  - `PCT2075_OS_FAULT_QUEUE_1` (default)
  - `PCT2075_OS_FAULT_QUEUE_2`
  - `PCT2075_OS_FAULT_QUEUE_4`
  - `PCT2075_OS_FAULT_QUEUE_6`

---

## Structures

### `pct2075_config_t`
| Field                  | Type                          | Description                                             |
|------------------------|-------------------------------|---------------------------------------------------------|
| `i2c_address`          | `uint16_t`                    | I2C device address                                      |
| `i2c_clock_speed`      | `uint32_t`                    | I2C SCL clock frequency (Hz)                            |
| `shutdown_enabled`     | `bool`                        | Enable shutdown mode (default: false)                   |
| `operation_mode`       | `pct2075_os_operation_modes_t`| OS output operation mode (default: comparator)          |
| `polarity`             | `pct2075_os_polarities_t`     | OS output polarity (default: active low)                |
| `fault_queue`          | `pct2075_os_fault_queues_t`   | Fault queue programming (default: 1)                    |
| `configure_setpoints`  | `bool`                        | Set-point temperature configuration (default: factory)  |
| `ots_temperature`      | `float`                       | Overtemperature shutdown set-point (°C)                 |
| `hys_temperature`      | `float`                       | Hysteresis set-point (°C)                               |
| `configure_sampling`   | `bool`                        | Custom sampling period enabled (default: factory)       |
| `sampling_period`      | `uint16_t`                    | Sampling period (ms) [100 to 3,100]                     |

### `pct2075_handle_t`
Opaque handle for sensor instance.

---

## API Reference

### Initialization & Removal

- `esp_err_t pct2075_init(const i2c_master_bus_handle_t master_handle, const pct2075_config_t *pct2075_config, pct2075_handle_t *pct2075_handle);`
    - Initialize and configure sensor.

- `esp_err_t pct2075_remove(pct2075_handle_t handle);`
    - Remove device from bus.

- `esp_err_t pct2075_delete(pct2075_handle_t handle);`
    - Remove and free handle.

### Measurement & Set-Point

- `esp_err_t pct2075_get_temperature(pct2075_handle_t handle, float *temperature);`
    - Read ambient temperature (°C).

- `esp_err_t pct2075_get_ots_temperature(pct2075_handle_t handle, float *temperature);`
    - Read overtemperature shutdown set-point.

- `esp_err_t pct2075_set_ots_temperature(pct2075_handle_t handle, const float temperature);`
    - Configure overtemperature shutdown set-point.

- `esp_err_t pct2075_get_hys_temperature(pct2075_handle_t handle, float *temperature);`
    - Read hysteresis set-point.

- `esp_err_t pct2075_set_hys_temperature(pct2075_handle_t handle, const float temperature);`
    - Configure hysteresis set-point.

### Sampling Period

- `esp_err_t pct2075_get_sampling_period(pct2075_handle_t handle, uint16_t *period);`
    - Query sampling period (ms).

- `esp_err_t pct2075_set_sampling_period(pct2075_handle_t handle, const uint16_t period);`
    - Set sampling period (ms).

### Mode & Polarity Control

- `esp_err_t pct2075_get_operation_mode(pct2075_handle_t handle, pct2075_os_operation_modes_t *operation_mode);`
- `esp_err_t pct2075_set_operation_mode(pct2075_handle_t handle, pct2075_os_operation_modes_t operation_mode);`

- `esp_err_t pct2075_get_polarity(pct2075_handle_t handle, pct2075_os_polarities_t *polarity);`
- `esp_err_t pct2075_set_polarity(pct2075_handle_t handle, pct2075_os_polarities_t polarity);`

### Fault Queue

- `esp_err_t pct2075_get_fault_queue(pct2075_handle_t handle, pct2075_os_fault_queues_t *fault_queue);`
- `esp_err_t pct2075_set_fault_queue(pct2075_handle_t handle, pct2075_os_fault_queues_t fault_queue);`

### Device Control

- `esp_err_t pct2075_disable(pct2075_handle_t handle);`  
    - Shutdown (low power)

- `esp_err_t pct2075_enable(pct2075_handle_t handle);`  
    - Wake up

### Firmware Version

- `const char* pct2075_get_fw_version(void);`
    - Get firmware version (string)

- `int32_t pct2075_get_fw_version_number(void);`
    - Get firmware version (integer)

---

## Dependencies

- `<esp_err.h>`
- `<driver/i2c_master.h>`
- `"pct2075_version.h"`
- `"type_utils.h"`

---

## References

- [NXP PCT2075 Datasheet](https://www.nxp.com/products/sensors/ic-digital-temperature-sensors/ic-digital-temperature-sensor-with-i2c-bus-pct2075:MCIMX6Q5EYM10A)
- ESP-IDF [I2C Master API documentation](https://docs.espressif.com/projects/esp-idf/en/latest/esp32s3/api-reference/peripherals/i2c.html)

---
# SHT4x Sensor Driver (`sht4x.h`)

Documentation for the ESP-IDF SHT4x sensor driver as implemented in [`sht4x.h`](https://github.com/K0I05/ESP32-S3_ESP-IDF_COMPONENTS/blob/abe79e3e36b81b1620f355af8c346d16a378e072/components/peripherals/i2c/esp_sht4x/include/sht4x.h).

---

## Overview

This component provides an ESP-IDF compatible driver for the SHT4x family of temperature and humidity sensors from Sensirion, using the I2C protocol. It supports advanced sensor features including heater control and measurement repeatability settings, with an interface for direct measurement acquisition and configuration.

- **Supported Device:** SHT40, SHT41, SHT45, etc. (SHT4x family)
- **Platform:** ESP-IDF (ESP32-S3)
- **Protocol:** I2C

---

## License

MIT License  
Copyright (c) 2024 Eric Gionet  
See LICENSE for details.

---

## Features

- I2C initialization and configuration for SHT4x sensors
- Support for high, medium, and low measurement repeatability
- Integrated heater mode management (for diagnostics or sensor cleaning)
- High-level API for temperature, humidity, and dewpoint measurement
- Direct access to measurement and config structures
- Firmware version query functions

---

## Usage Example

```c
#include "sht4x.h"

sht4x_config_t config = SHT4X_CONFIG_DEFAULT;
sht4x_handle_t sensor;
esp_err_t ret = sht4x_init(master_bus, &config, &sensor);
if (ret == ESP_OK) {
    float temp, rh;
    sht4x_get_measurement(sensor, &temp, &rh);
    // temp: degrees Celsius, rh: percent
}
```

---

## Macros

- `SHT4X_CONFIG_DEFAULT`  
  Default configuration for SHT4x operation:
  ```c
  #define SHT4X_CONFIG_DEFAULT { \
    .i2c_address    = I2C_SHT4X_DEV_ADDR_LO, \
    .i2c_clock_speed= I2C_SHT4X_DEV_CLK_SPD, \
    .repeat_mode    = SHT4X_REPEAT_HIGH, \
    .heater_mode    = SHT4X_HEATER_OFF }
  ```
  - Use `.repeat_mode` for measurement repeatability (resolution vs. speed)
  - Use `.heater_mode` for sensor heater state (diagnostics or cleaning)

---

## Constants

| Name                        | Value      | Description                      |
|-----------------------------|------------|----------------------------------|
| I2C_SHT4X_DEV_CLK_SPD       | 100000     | Default I2C SCL clock (Hz)       |
| I2C_SHT4X_DEV_ADDR_LO       | 0x44       | I2C address: ADDR floating/low   |
| I2C_SHT4X_DEV_ADDR_HI       | 0x45       | I2C address: ADDR high           |

---

## Enumerations

- **Repeatability:**  
  - `SHT4X_REPEAT_HIGH` (high resolution, slower)
  - `SHT4X_REPEAT_MEDIUM`
  - `SHT4X_REPEAT_LOW` (faster, lower resolution)

- **Heater Modes:**  
  - `SHT4X_HEATER_OFF`
  - `SHT4X_HEATER_HIGH_LONG`, `SHT4X_HEATER_HIGH_SHORT`
  - `SHT4X_HEATER_MEDIUM_LONG`, `SHT4X_HEATER_MEDIUM_SHORT`
  - `SHT4X_HEATER_LOW_LONG`, `SHT4X_HEATER_LOW_SHORT`

---

## Structures

### `sht4x_config_t`
| Field           | Type                  | Description                    |
|-----------------|-----------------------|--------------------------------|
| `i2c_address`   | `uint16_t`            | I2C device address             |
| `i2c_clock_speed`| `uint32_t`           | I2C SCL clock frequency (Hz)   |
| `repeat_mode`   | `sht4x_repeat_modes_t`| Measurement repeatability mode |
| `heater_mode`   | `sht4x_heater_modes_t`| Heater mode setting            |

### `sht4x_data_t`
| Field        | Type    | Description                         |
|--------------|---------|-------------------------------------|
| `temperature`| float   | Measured temperature (°C)           |
| `humidity`   | float   | Measured relative humidity (%)      |
| `dewpoint`   | float   | Calculated dew-point (°C)           |

### `sht4x_handle_t`
Opaque handle for sensor instance.

---

## API Reference

### Initialization & Removal

- `esp_err_t sht4x_init(const i2c_master_bus_handle_t master_handle, const sht4x_config_t *sht4x_config, sht4x_handle_t *sht4x_handle);`
    - Initialize sensor and get handle.

- `esp_err_t sht4x_remove(sht4x_handle_t handle);`
    - Remove from bus.

- `esp_err_t sht4x_delete(sht4x_handle_t handle);`
    - Remove and deallocate handle.

### Measurement & Data Acquisition

- `esp_err_t sht4x_get_measurement(sht4x_handle_t handle, float *temperature, float *humidity);`
    - Returns temperature (°C) and humidity (%).

- `esp_err_t sht4x_get_measurements(sht4x_handle_t handle, float *temperature, float *humidity, float *dewpoint);`
    - Returns temperature, humidity, dewpoint.

- `esp_err_t sht4x_get_data(sht4x_handle_t handle, sht4x_data_t *data);`
    - Stores all measurements in `sht4x_data_t`.

### Repeat/Heater Mode Control

- `esp_err_t sht4x_get_repeat_mode(sht4x_handle_t handle, sht4x_repeat_modes_t *mode);`
- `esp_err_t sht4x_set_repeat_mode(sht4x_handle_t handle, sht4x_repeat_modes_t mode);`

- `esp_err_t sht4x_get_heater_mode(sht4x_handle_t handle, sht4x_heater_modes_t *mode);`
- `esp_err_t sht4x_set_heater_mode(sht4x_handle_t handle, sht4x_heater_modes_t mode);`

### Control & Version

- `esp_err_t sht4x_reset(sht4x_handle_t handle);`
    - Issues soft-reset

- `const char* sht4x_get_fw_version(void);`
    - Get driver version (X.X.X string)

- `int32_t sht4x_get_fw_version_number(void);`
    - Get driver version (integer)

---

## Dependencies

- `<esp_err.h>`
- `<driver/i2c_master.h>`
- `"sht4x_version.h"`
- `"type_utils.h"`

---

## References

- [Sensirion SHT4x Datasheet](https://sensirion.com/products/catalog/SHT4x/)
- ESP-IDF [I2C Master API docs](https://docs.espressif.com/projects/esp-idf/en/latest/esp32s3/api-reference/peripherals/i2c.html)

---
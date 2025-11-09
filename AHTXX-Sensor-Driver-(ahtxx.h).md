# AHTXX Sensor Driver (ahtxx.h)

This document provides comprehensive information about the AHTXX sensor driver implemented in [`ahtxx.h`](https://github.com/K0I05/ESP32-S3_ESP-IDF_COMPONENTS/blob/abe79e3e36b81b1620f355af8c346d16a378e072/components/peripherals/i2c/esp_ahtxx/include/ahtxx.h). The driver supports the AHT10, AHT20, AHT21, AHT25, and AHT30 temperature and humidity sensor families using ESP-IDF’s I2C master API.

---

## Overview

This driver abstracts the initialization, configuration, and data acquisition for AHTXX sensor types. It enables reading temperature, humidity, and dewpoint values in a consistent way, regardless of the specific sensor model.

- **Supported Sensor Types:** AHT10, AHT20, AHT21, AHT25, AHT30  
- **Platform:** ESP-IDF (ESP32-S3)
- **Protocol:** I2C

---

## License

MIT License  
Copyright (c) 2024 Eric Gionet  
See LICENSE file for full terms.

---

## Features

- Initialization and configuration of the sensor via I2C.
- Measurement acquisition: temperature (°C), humidity (%), and dewpoint (°C).
- Status query: busy and calibration flags.
- Soft-reset capabilities.
- Firmware version queries.

---

## Usage Example

```c
#include "ahtxx.h"

ahtxx_config_t config = AHT30_CONFIG_DEFAULT;
ahtxx_handle_t sensor;
esp_err_t ret = ahtxx_init(master_bus, &config, &sensor);
if (ret == ESP_OK) {
    float temp, hum;
    ahtxx_get_measurement(sensor, &temp, &hum);
    // Use temperature and humidity values
}
```

---

## Macros

These macros provide default configuration for each supported sensor:

- `AHT30_CONFIG_DEFAULT`
- `AHT25_CONFIG_DEFAULT`
- `AHT21_CONFIG_DEFAULT`
- `AHT20_CONFIG_DEFAULT`
- `AHT10_CONFIG_DEFAULT`

Each macro expands to a default `ahtxx_config_t` initialization.

```c
#define AHT30_CONFIG_DEFAULT { \
    .i2c_address     = I2C_AHTXX_DEV_ADDR, \
    .i2c_clock_speed = I2C_AHTXX_DEV_CLK_SPD, \
    .sensor_type     = AHTXX_AHT30 }
```

---

## Enumerations

### `ahtxx_sensor_types_t`

Represents the supported AHTXX sensor variants:

- `AHTXX_AHT10`
- `AHTXX_AHT20`
- `AHTXX_AHT21`
- `AHTXX_AHT25`
- `AHTXX_AHT30`

---

## Structures

### `ahtxx_config_t`

Configuration for driver initialization:

| Field           | Type                | Description                                      |
|-----------------|---------------------|--------------------------------------------------|
| `i2c_address`   | `uint16_t`          | Device's I2C address (default: 0x38)             |
| `i2c_clock_speed` | `uint32_t`        | SCL speed (Hz, default: 100kHz)                  |
| `sensor_type`   | `ahtxx_sensor_types_t` | Sensor model enum value                       |

### `ahtxx_handle_t`

Opaque handle representing an initialized sensor instance.

---

## API Reference

### Initialization & Removal

- `esp_err_t ahtxx_init(const i2c_master_bus_handle_t master_handle, const ahtxx_config_t *ahtxx_config, ahtxx_handle_t *ahtxx_handle)`
    - Initialize sensor and attach to I2C bus.

- `esp_err_t ahtxx_remove(ahtxx_handle_t handle)`
    - Remove sensor from bus.

- `esp_err_t ahtxx_delete(ahtxx_handle_t handle)`
    - Remove and free handle.

### Measurement

- `esp_err_t ahtxx_get_measurement(ahtxx_handle_t handle, float *temperature, float *humidity)`
    - Read temperature and humidity.

- `esp_err_t ahtxx_get_measurements(ahtxx_handle_t handle, float *temperature, float *humidity, float *dewpoint)`
    - As above, also calculates dewpoint.

### Status

- `esp_err_t ahtxx_get_busy_status(ahtxx_handle_t handle, bool *busy)`
    - Query sensor busy flag.

- `esp_err_t ahtxx_get_calibration_status(ahtxx_handle_t handle, bool *calibrated)`
    - Query calibration flag.

- `esp_err_t ahtxx_get_status(ahtxx_handle_t handle, bool *busy, bool *calibrated)`
    - Query both flags.

- `esp_err_t ahtxx_reset(ahtxx_handle_t handle)`
    - Issue soft-reset and reinitialize sensor.

### Firmware Version

- `const char* ahtxx_get_fw_version(void)`
    - Returns driver version as string.

- `int32_t ahtxx_get_fw_version_number(void)`
    - Returns version as integer.

---

## Constants

- `I2C_AHTXX_DEV_CLK_SPD`: Default SCL frequency (100kHz)
- `I2C_AHTXX_DEV_ADDR`: Default I2C address (0x38)

---

## Dependencies

- `<esp_err.h>`
- `<driver/i2c_master.h>`
- `<stdint.h>`, `<stdbool.h>`
- `"ahtxx_version.h"`
- `"type_utils.h"`

---

## Notes

- Sensor types may have distinct initialization routines as per their datasheets.
- Macros help quickly set up default configs for each sensor variant.
- All interactions use standard ESP-IDF error codes.

---

## References

- [AHTXX Datasheets](https://aosong.com/en/products/)
- ESP-IDF [I2C Master API documentation](https://docs.espressif.com/projects/esp-idf/en/latest/esp32s3/api-reference/peripherals/i2c.html)

---
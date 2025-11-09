# SGP4x Sensor Driver (`sgp4x.h`)

Documentation for the ESP-IDF SGP4x sensor driver as implemented in [`sgp4x.h`](https://github.com/K0I05/ESP32-S3_ESP-IDF_COMPONENTS/blob/abe79e3e36b81b1620f355af8c346d16a378e072/components/peripherals/i2c/esp_sgp4x/include/sgp4x.h).

---

## Overview

This ESP-IDF component provides a driver for Sensirion SGP4x series gas sensors (e.g., SGP41) via I2C. It supports initialization, measurement modes, self-testing, and heater management, including compensation for ambient temperature and humidity.

- **Supported Devices:** SGP41 (SGP40 not implemented)
- **Platform:** ESP32-S3 (ESP-IDF)
- **Protocol:** I2C

---

## License

MIT License  
Copyright (c) 2024 Eric Gionet  
See LICENSE for details.

---

## Features

- Initialization and removal of SGP4x devices on the I2C bus
- Measurement of raw VOC and NOx signals
- Support for compensated (temperature & humidity) measurements
- Conditioning routines for accurate NOx readings at startup
- Built-in self-test for MOX material/hotplate integrity
- Heater control (on/off and idle mode)
- Soft-reset and firmware version access

---

## Quick Usage Example

```c
#include "sgp4x.h"

sgp4x_config_t config = SGP41_CONFIG_DEFAULT;
sgp4x_handle_t sensor;
esp_err_t ret = sgp4x_init(master_i2c_bus, &config, &sensor);

if (ret == ESP_OK) {
    uint16_t sraw_voc, sraw_nox;
    sgp4x_measure_signals(sensor, &sraw_voc, &sraw_nox);
    // Use sraw_voc, sraw_nox (raw ticks proportional to MOX resistance)
}
```

---

## Macros

- `SGP41_CONFIG_DEFAULT`:  
  Quickly instantiate default configuration for SGP41
  ```c
  #define SGP41_CONFIG_DEFAULT { \
    .i2c_address        = I2C_SGP4X_DEV_ADDR, \
    .i2c_clock_speed    = I2C_SGP4X_DEV_CLK_SPD, \
    .dev_version        = SGP4X_VERSION_SGP41 \
  }
  ```

---

## Constants

| Name                  | Value     | Description                       |
|-----------------------|-----------|-----------------------------------|
| I2C_SGP4X_DEV_CLK_SPD | 100000    | Default I2C SCL frequency (Hz)    |
| I2C_SGP4X_DEV_ADDR    | 0x59      | Default device address            |

---

## Enumerations

- **Device Versions:**  
  - `SGP4X_VERSION_SGP40` (not implemented)  
  - `SGP4X_VERSION_SGP41`

---

## Structures

### `sgp4x_config_t`
| Field           | Type            | Description                |
|-----------------|-----------------|----------------------------|
| `i2c_address`   | `uint16_t`      | I2C device address         |
| `i2c_clock_speed`| `uint32_t`     | Clock speed (Hz)           |
| `dev_version`   | `sgp4x_versions_t`| SGP4x version/model   |

### `sgp4x_self_test_result_t`
Union with:
- Pixel failure bits:  
  - `voc_pixel_failed`  
  - `nox_pixel_failed`  
- Raw integrity byte

### `sgp4x_handle_t`
Opaque handle for the device instance.

---

## API Reference

### Initialization & Removal

- `sgp4x_init(master_handle, const sgp4x_config_t *, sgp4x_handle_t *)`
- `sgp4x_remove(sgp4x_handle_t)`
- `sgp4x_delete(sgp4x_handle_t)`

### Measurement & Conditioning

- **Conditioning (at power-up):**  
  - `sgp4x_execute_compensated_conditioning(handle, temperature, humidity, sraw_voc)`  
  - `sgp4x_execute_conditioning(handle, sraw_voc)`  
  Run for the first 10 seconds after power-on for NOx accuracy.

- **Signal Measurement:**  
  - `sgp4x_measure_compensated_signals(handle, temperature, humidity, sraw_voc, sraw_nox)`  
  - `sgp4x_measure_signals(handle, sraw_voc, sraw_nox)`  
  Measure VOC and NOx ticks (proportional to resistance).

### Self-Test

- `sgp4x_execute_self_test(handle, sgp4x_self_test_result_t *result)`
  - Tests MOX and hotplate integrity.

### Heater Control

- `sgp4x_disable_heater(handle)`
  - Turns off hotplate, puts SGP4x in idle mode.

### Sensor Reset

- `sgp4x_reset(handle)`
    - Soft reset and re-initialization.

### Firmware Version

- `sgp4x_get_fw_version()`
    - Returns firmware version string (X.X.X)

- `sgp4x_get_fw_version_number()`
    - Returns version as integer

---

## Dependencies

- `<esp_err.h>`
- `<driver/i2c_master.h>`
- `"sgp4x_version.h"`
- `"type_utils.h"`

---

## References

- [Sensirion SGP4x Datasheet](https://sensirion.com/products/catalog/SGP41/)
- ESP-IDF [I2C Master API documentation](https://docs.espressif.com/projects/esp-idf/en/latest/esp32s3/api-reference/peripherals/i2c.html)

---
# VEML6040 Sensor Driver (`veml6040.h`)

Documentation for the ESP-IDF VEML6040 sensor driver as implemented in [`veml6040.h`](https://github.com/K0I05/ESP32-S3_ESP-IDF_COMPONENTS/blob/abe79e3e36b81b1620f355af8c346d16a378e072/components/peripherals/i2c/esp_veml6040/include/veml6040.h).

---

## Overview

This component provides an ESP-IDF compatible driver for the VEML6040 color sensor (Vishay), which measures RGBW illuminance over I2C. The API enables configuration of integration times, modes, and triggers, as well as reading color channel values and power management.

- **Supported Device:** VEML6040 (RGBW Color Sensor)
- **Platform:** ESP32-S3 (ESP-IDF)
- **Protocol:** I2C

---

## License

MIT License  
Copyright (c) 2024 Eric Gionet  
See LICENSE for details.

---

## Features

- Read red, green, blue, and white illuminance channels individually or all at once (lux)
- Configure integration time, trigger method, and detection mode
- Shutdown and enable/wakeup for power management
- Firmware version query functions

---

## Usage Example

```c
#include "veml6040.h"

veml6040_config_t config = VEML6040_CONFIG_DEFAULT;
veml6040_handle_t sensor;
esp_err_t ret = veml6040_init(master_bus, &config, &sensor);
if (ret == ESP_OK) {
    float red, green, blue, white;
    veml6040_get_als(sensor, &red, &green, &blue, &white);
    // Use color readings (lux values)
}
```

---

## Macros

- `VEML6040_CONFIG_DEFAULT`
  ```c
  #define VEML6040_CONFIG_DEFAULT { \
      .i2c_address      = I2C_VEML6040_DEV_ADDR, \
      .i2c_clock_speed  = I2C_VEML6040_DEV_CLK_SPD, \
      .integration_time = VEML6040_INTEGRATION_TIME_160MS, \
      .shutdown_enabled = false, \
      .mode             = VEML6040_MODE_AUTO, \
      .trigger_method   = VEML6040_TRIGGER_NONE, \
  }
  ```
  This macro provides default configuration for quick setup.

---

## Constants

| Name                      | Value      | Description                     |
|---------------------------|------------|---------------------------------|
| I2C_VEML6040_DEV_CLK_SPD  | 100000     | I2C SCL clock (Hz)              |
| I2C_VEML6040_DEV_ADDR     | 0x10       | Device I2C address              |

---

## Enumerations

- **Channels:**  
  - `VEML6040_CHANNEL_RED`
  - `VEML6040_CHANNEL_GREEN`
  - `VEML6040_CHANNEL_BLUE`
  - `VEML6040_CHANNEL_WHITE`

- **Integration Times:**  
  - `VEML6040_INTEGRATION_TIME_40MS`, `80MS`, `160MS`, `320MS`, `640MS`, `1280MS`

- **Trigger Methods:**  
  - `VEML6040_TRIGGER_NONE` (no trigger)
  - `VEML6040_TRIGGER_ONE_TIME` (one detect cycle)

- **Modes:**  
  - `VEML6040_MODE_AUTO` (automatic)
  - `VEML6040_MODE_MANUAL` (manual force)

---

## Structures

### `veml6040_config_t`

| Field             | Type                          | Description                           |
|-------------------|------------------------------|---------------------------------------|
| `i2c_address`     | `uint16_t`                   | Device I2C address                    |
| `i2c_clock_speed` | `uint32_t`                   | I2C SCL clock speed (Hz)              |
| `integration_time`| `veml6040_integration_times_t`| Integration time (exposure)          |
| `shutdown_enabled`| `bool`                       | Enable shutdown mode                  |
| `mode`            | `veml6040_modes_t`           | Device operation mode                 |
| `trigger_method`  | `veml6040_triggers_t`        | Trigger method                        |

### `veml6040_handle_t`

Opaque handle for sensor instance.

---

## API Reference

### Initialization & Removal

- `veml6040_init(i2c_master_bus_handle_t, const veml6040_config_t *, veml6040_handle_t *)`
- `veml6040_remove(veml6040_handle_t)`
- `veml6040_delete(veml6040_handle_t)`

### Channel Readout

- `veml6040_get_red_als(veml6040_handle_t, float *)`
- `veml6040_get_green_als(veml6040_handle_t, float *)`
- `veml6040_get_blue_als(veml6040_handle_t, float *)`
- `veml6040_get_white_als(veml6040_handle_t, float *)`
- `veml6040_get_als(veml6040_handle_t, float *red, float *green, float *blue, float *white)`

### Configuration

- `veml6040_get_integration_time(veml6040_handle_t, veml6040_integration_times_t *)`
- `veml6040_set_integration_time(veml6040_handle_t, veml6040_integration_times_t)`
- `veml6040_get_trigger_method(veml6040_handle_t, veml6040_triggers_t *)`
- `veml6040_set_trigger_method(veml6040_handle_t, veml6040_triggers_t)`
- `veml6040_get_mode(veml6040_handle_t, veml6040_modes_t *)`
- `veml6040_set_mode(veml6040_handle_t, veml6040_modes_t)`

### Power Management

- `veml6040_enable(veml6040_handle_t)`
- `veml6040_disable(veml6040_handle_t)`

### Firmware Version

- `veml6040_get_fw_version()`
- `veml6040_get_fw_version_number()`

---

## Dependencies

- `<esp_err.h>`
- `<driver/i2c_master.h>`
- `"veml6040_version.h"`
- `"type_utils.h"`

---

## References

- [VEML6040 Datasheet](https://www.vishay.com/doc?84276)
- ESP-IDF [I2C Master API documentation](https://docs.espressif.com/projects/esp-idf/en/latest/esp32s3/api-reference/peripherals/i2c.html)

---
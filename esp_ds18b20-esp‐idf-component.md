# DS18B20 Temperature Sensor Driver (`ds18b20.h`)

Documentation for the ESP-IDF DS18B20 temperature sensor driver as implemented in [`ds18b20.h`](https://github.com/K0I05/ESP32-S3_ESP-IDF_COMPONENTS/blob/abe79e3e36b81b1620f355af8c346d16a378e072/components/peripherals/owb/esp_ds18b20/include/ds18b20.h).

---

## Overview

This ESP-IDF component provides a driver for Dallas DS18B20 1-Wire temperature sensors. It supports detection and management of devices on the 1-wire bus, including resolution and alarm threshold configuration, temperature acquisition, and device power management.

- **Supported Devices:** DS18B20 (Dallas 1-Wire Temperature Sensor)
- **Platform:** ESP32-S3 (ESP-IDF)
- **Protocol:** 1-Wire (OWB)

---

## License

MIT License  
Copyright (c) 2024 Eric Gionet  
See LICENSE for details.

---

## Features

- Detect and initialize up to 10 DS18B20 devices on a 1-wire bus
- Configure measurement resolution (9-12 bits)
- Set, read, and trigger temperature alarms (high/low thresholds)
- Temperature conversion and reading via 1-wire bus
- Power management for sensors (no support for parasitic-powered devices)
- Firmware version query functions

---

## Usage Example

```c
#include "ds18b20.h"

ds18b20_config_t config = DS18B20_CONFIG_DEFAULT;
ds18b20_handle_t sensor;
onewire_device_t device;
esp_err_t ret = ds18b20_init(&device, &config, &sensor);

if (ret == ESP_OK) {
    float temp;
    ds18b20_trigger_temperature_conversion(sensor);
    ds18b20_get_measurement(sensor, &temp);
    // temp is in degrees Celsius
}
```

---

## Macros

- `DS18B20_CONFIG_DEFAULT`
  ```c
  #define DS18B20_CONFIG_DEFAULT { \
    .resolution      = DS18B20_RESOLUTION_10BIT, \
    .trigger_enabled = false \
  }
  ```

---

## Constants & Enumerations

- **Resolution:**
  - `DS18B20_RESOLUTION_9BIT`: 0.5°C, ~94ms conversion
  - `DS18B20_RESOLUTION_10BIT`: 0.25°C, ~188ms
  - `DS18B20_RESOLUTION_11BIT`: 0.125°C, ~375ms
  - `DS18B20_RESOLUTION_12BIT`: 0.0625°C, ~750ms

---

## Structures

### `ds18b20_config_t`

| Field             | Type                     | Description                       |
|-------------------|-------------------------|-----------------------------------|
| `resolution`      | ds18b20_resolutions_t   | Measurement resolution            |
| `trigger_enabled` | bool                    | Enable high/low alarm triggers    |
| `trigger_high`    | int8_t                  | High alarm threshold (°C)         |
| `trigger_low`     | int8_t                  | Low alarm threshold (°C)          |

### `ds18b20_scratchpad_t`

Represents RAM scratchpad for data register access and configuration info.

### `ds18b20_handle_t`

Opaque handle for device instance.

---

## API Reference

### Device Detection & Validation

- `ds18b20_detect(onewire_bus_handle_t owb_handle, onewire_device_t *devices, uint8_t device_size, uint8_t *device_count);`
    - Detect up to 10 devices on bus.

- `ods18b20_validate_address(const onewire_device_address_t address);`
    - Check address family code = `0x28` for DS18B20.

### Initialization & Removal

- `ds18b20_init(onewire_device_t *device, const ds18b20_config_t *ds18b20_config, ds18b20_handle_t *ds18b20_handle);`
    - Initializes a sensor.

- `ds18b20_delete(ds18b20_handle_t handle);`
    - Removes sensor and frees handle.

### Measurement

- `ds18b20_trigger_temperature_conversion(ds18b20_handle_t handle);`
    - Trigger conversion (call before reading temp).

- `ds18b20_get_measurement(ds18b20_handle_t handle, float *temperature);`
    - Read last temperature (after triggering conversion).

- `ds18b20_get_temperature(ds18b20_handle_t handle, float *temperature);`
    - Trigger conversion AND read temperature.

### Resolution & Alarm Thresholds

- `ds18b20_get_resolution(ds18b20_handle_t, ds18b20_resolutions_t *);`
- `ds18b20_set_resolution(ds18b20_handle_t, ds18b20_resolutions_t);`
- `ds18b20_get_alarm_thresholds(ds18b20_handle_t, int8_t *high, int8_t *low);`
- `ds18b20_set_alarm_thresholds(ds18b20_handle_t, int8_t high, int8_t low);`

### Alarm & Power Mode

- `ds18b20_alarm_triggered(ds18b20_handle_t, bool *alarm);`
- `ds18b20_get_power_supply_mode(ds18b20_handle_t, bool *parasitic);`

### Status

- `ds18b20_connected(ds18b20_handle_t, bool *connected);`

### Firmware Version

- `ds18b20_get_fw_version(void);`
- `ds18b20_get_fw_version_number(void);`

---

## Dependencies

- `<esp_err.h>`
- `<stdint.h>`, `<stdbool.h>`
- `<onewire_bus.h>`, `<onewire_device.h>`
- `"ds18b20_version.h"`

---

## References

- [DS18B20 Datasheet](https://datasheets.maximintegrated.com/en/ds/DS18B20.pdf)
- [Espressif ESP-BSP Example](https://github.com/espressif/esp-bsp/components/ds18b20/)
- [DavidAntliff ESP32-DS18B20](https://github.com/DavidAntliff/esp32-ds18b20)
- [Adafruit DallasTemperature](https://github.com/adafruit/MAX31850_DallasTemp)

---
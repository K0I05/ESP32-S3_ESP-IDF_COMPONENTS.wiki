# BMP390 Sensor Driver (bmp390.h)

Documentation for the BMP390 sensor ESP-IDF component, as defined in [`bmp390.h`](https://github.com/K0I05/ESP32-S3_ESP-IDF_COMPONENTS/blob/abe79e3e36b81b1620f355af8c346d16a378e072/components/peripherals/i2c/esp_bmp390/include/bmp390.h).

---

## Overview

This driver provides abstraction for interfacing the Bosch BMP390 sensor via ESP-IDF’s I2C master API. BMP390 is a high-performance barometric pressure and temperature sensor. The API exposes configuration, initialization, status and measurement functions, supporting various operation modes, data rates and oversampling options.

- **Supported Device:** BMP390
- **Platform:** ESP-IDF (ESP32-S3)
- **Protocol:** I2C

---

## License

MIT License  
Copyright (c) 2024 Eric Gionet  
See LICENSE for details.

---

## Features

- Initialization and configuration via I2C master interface
- Pressure and temperature measurement queries
- Status queries (data/command readiness)
- Configurable power modes, oversampling, IIR filter, and output data rate
- Firmware version query interface

---

## Usage Example

```c
#include "bmp390.h"

bmp390_config_t config = BMP390_CONFIG_DEFAULT;
bmp390_handle_t sensor;
esp_err_t ret = bmp390_init(master_bus, &config, &sensor);
if (ret == ESP_OK) {
    float temp, pres;
    bmp390_get_measurements(sensor, &temp, &pres);
    // Use the temperature and pressure readings
}
```

---

## Macros

- `BMP390_CONFIG_DEFAULT`  
  Default configuration macro for a fast sensor setup, equivalent to:

```c
#define BMP390_CONFIG_DEFAULT { \
    .i2c_address                = I2C_BMP390_DEV_ADDR_HI, \
    .i2c_clock_speed            = I2C_BMP390_DEV_CLK_SPD, \
    .power_mode                 = BMP390_POWER_MODE_FORCED, \
    .iir_filter                 = BMP390_IIR_FILTER_OFF, \
    .pressure_oversampling      = BMP390_PRESSURE_OVERSAMPLING_8X, \
    .temperature_oversampling   = BMP390_TEMPERATURE_OVERSAMPLING_8X, \
    .output_data_rate           = BMP390_ODR_40MS }
```

---

## Constants

| Name                    | Value          | Description                                     |
|-------------------------|---------------|-------------------------------------------------|
| `I2C_BMP390_DEV_CLK_SPD`| 100000 (Hz)   | Default SCL frequency                           |
| `I2C_BMP390_DEV_ADDR_LO`| 0x76          | Address when ADDR pin LOW                       |
| `I2C_BMP390_DEV_ADDR_HI`| 0x77          | Address when ADDR pin HIGH                      |

---

## Enumerations

### IIR Filter

- `BMP390_IIR_FILTER_OFF`, `BMP390_IIR_FILTER_1`, ..., `BMP390_IIR_FILTER_127`

### Output Data Rate

- `BMP390_ODR_5MS`, `BMP390_ODR_10MS`, ..., `BMP390_ODR_640MS`
- TODO: Periods up to 655.36s are also possible (see datasheet).

### Power Modes

- `BMP390_POWER_MODE_SLEEP`
- `BMP390_POWER_MODE_FORCED`
- `BMP390_POWER_MODE_FORCED1`
- `BMP390_POWER_MODE_NORMAL`

### Pressure Oversampling

- `BMP390_PRESSURE_OVERSAMPLING_SKIPPED`, `BMP390_PRESSURE_OVERSAMPLING_2X`, `BMP390_PRESSURE_OVERSAMPLING_4X`, `BMP390_PRESSURE_OVERSAMPLING_8X`, `BMP390_PRESSURE_OVERSAMPLING_16X`, `BMP390_PRESSURE_OVERSAMPLING_32X`

### Temperature Oversampling

- `BMP390_TEMPERATURE_OVERSAMPLING_SKIPPED`, `BMP390_TEMPERATURE_OVERSAMPLING_2X`, ..., `BMP390_TEMPERATURE_OVERSAMPLING_32X`

---

## Structures

### `bmp390_config_t`

Configuration for sensor operation:

| Field                    | Type                                   | Description                             |
|--------------------------|----------------------------------------|-----------------------------------------|
| `i2c_address`            | `uint16_t`                             | I2C address                            |
| `i2c_clock_speed`        | `uint32_t`                             | SCL frequency (Hz)                     |
| `iir_filter`             | `bmp390_iir_filters_t`                 | IIR filter coefficient                 |
| `pressure_oversampling`  | `bmp390_pressure_oversampling_t`       | Pressure oversampling setting           |
| `temperature_oversampling`| `bmp390_temperature_oversampling_t`   | Temperature oversampling setting        |
| `output_data_rate`       | `bmp390_output_data_rates_t`           | Output data rate selection              |
| `power_mode`             | `bmp390_power_modes_t`                 | Power mode                             |

### `bmp390_handle_t`

Opaque handle to sensor.

---

## API Reference

### Initialization & Removal

- `esp_err_t bmp390_init(i2c_master_bus_handle_t master_handle, const bmp390_config_t *bmp390_config, bmp390_handle_t *bmp390_handle)`
    - Initializes sensor with configuration.

- `esp_err_t bmp390_remove(bmp390_handle_t handle)`
    - Removes device from I2C master bus.

- `esp_err_t bmp390_delete(bmp390_handle_t handle)`
    - Deallocates handle and removes device.

### Measurement

- `esp_err_t bmp390_get_measurements(bmp390_handle_t handle, float *temperature, float *pressure)`
    - Returns temperature (°C) and pressure (Pa).

### Status

- `esp_err_t bmp390_get_status(bmp390_handle_t handle, bool *temperature_ready, bool *pressure_ready, bool *command_ready)`
    - Data and command readiness.

- `esp_err_t bmp390_get_data_status(bmp390_handle_t handle, bool *temperature_ready, bool *pressure_ready)`
    - Data readiness.

### Configuration Query/Update

- `esp_err_t bmp390_get_power_mode(bmp390_handle_t handle, bmp390_power_modes_t *power_mode)`
- `esp_err_t bmp390_set_power_mode(bmp390_handle_t handle, bmp390_power_modes_t power_mode)`

- `esp_err_t bmp390_get_pressure_oversampling(bmp390_handle_t handle, bmp390_pressure_oversampling_t *oversampling)`
- `esp_err_t bmp390_set_pressure_oversampling(bmp390_handle_t handle, bmp390_pressure_oversampling_t oversampling)`

- `esp_err_t bmp390_get_temperature_oversampling(bmp390_handle_t handle, bmp390_temperature_oversampling_t *oversampling)`
- `esp_err_t bmp390_set_temperature_oversampling(bmp390_handle_t handle, bmp390_temperature_oversampling_t oversampling)`

- `esp_err_t bmp390_get_output_data_rate(bmp390_handle_t handle, bmp390_output_data_rates_t *output_data_rate)`
- `esp_err_t bmp390_set_output_data_rate(bmp390_handle_t handle, bmp390_output_data_rates_t output_data_rate)`

- `esp_err_t bmp390_get_iir_filter(bmp390_handle_t handle, bmp390_iir_filters_t *iir_filter)`
- `esp_err_t bmp390_set_iir_filter(bmp390_handle_t handle, bmp390_iir_filters_t iir_filter)`

### Sensor Control

- `esp_err_t bmp390_reset(bmp390_handle_t handle)`
    - Soft-reset to reinitialize registers.

### Firmware Version

- `const char* bmp390_get_fw_version(void)`
    - Returns driver version string (format X.X.X).

- `int32_t bmp390_get_fw_version_number(void)`
    - Returns driver version as integer.

---

## Dependencies

- `<esp_err.h>`
- `<driver/i2c_master.h>`
- `"bmp390_version.h"`
- `"type_utils.h"`
- `<stdint.h>`, `<stdbool.h>`

---

## Datasheet & References

- [Bosch BMP390 Datasheet](https://www.bosch-sensortec.com/products/environmental-sensors/pressure-sensors/bmp390/)
- ESP-IDF [I2C Master Documentation](https://docs.espressif.com/projects/esp-idf/en/latest/esp32s3/api-reference/peripherals/i2c.html)

---
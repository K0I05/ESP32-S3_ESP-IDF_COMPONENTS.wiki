# Pressure Tendency Library (`pressure_tendency.h`)

Documentation for the ESP-IDF air pressure tendency utility as implemented in [`pressure_tendency.h`](https://github.com/K0I05/ESP32-S3_ESP-IDF_COMPONENTS/blob/abe79e3e36b81b1620f355af8c346d16a378e072/components/utilities/esp_pressure_tendency/include/pressure_tendency.h).

---

## Overview

This library provides air pressure tendency analysis for ESP-IDF-based sensors, such as barometers. It determines pressure trend codes (rising, steady, falling, unknown, training) based on the variance of samples collected over 3-hour or 6-hour periods. Use it in weather and environmental monitoring to track the direction of barometric change, helpful for forecasting and reporting.

- **Supported Analysis Periods:** 3-hour, 6-hour
- **Input:** Float air pressure values (mbar or hPa)
- **Output:** Tendency code & value (rising, falling, steady, etc.)

---

## License

MIT License  
Copyright (c) 2024 Eric Gionet  
See LICENSE for details.

---

## Features

- Pressure tendency calculation for 3-hour or 6-hour intervals
- Enum codes for reporting tendency: unknown, rising, steady, falling, training
- Automatic sample buffer sizing (based on interval and period)
- Easy API for analysis, reset, and handle management
- Version info helpers

---

## Usage Example

```c
#include "pressure_tendency.h"

pressure_tendency_handle_t tendency_handle;
pressure_tendency_init(60, PRESSURE_TENDENCY_3HR_PERIOD, &tendency_handle); // 1 sample per minute

// Each minute, push new sample:
float pressure_sample = ...; // mbar or hPa from sensor
pressure_tendency_codes_t code;
float change;
pressure_tendency_analysis(tendency_handle, pressure_sample, &code, &change);

// Interpret code
const char* code_str = pressure_tendency_code_to_string(code);

// To reset buffer:
pressure_tendency_reset(tendency_handle);

// After application finished:
pressure_tendency_delete(tendency_handle);
```

---

## Enumerations

### Pressure Tendency Code

- `PRESSURE_TENDENCY_CODE_UNKNOWN`   – tendency unknown
- `PRESSURE_TENDENCY_CODE_RISING`    – pressure rising
- `PRESSURE_TENDENCY_CODE_STEADY`    – pressure steady
- `PRESSURE_TENDENCY_CODE_FALLING`   – pressure falling
- `PRESSURE_TENDENCY_CODE_TRAINING`  – insufficient samples ("training")

### Analysis Period

- `PRESSURE_TENDENCY_3HR_PERIOD` – analyze last 3 hours
- `PRESSURE_TENDENCY_6HR_PERIOD` – analyze last 6 hours

---

## API Reference

- `const char* pressure_tendency_code_to_string(pressure_tendency_codes_t code);`
    - Converts code to human-readable string

- `esp_err_t pressure_tendency_init(uint16_t sampling_interval, pressure_tendency_periods_t period, pressure_tendency_handle_t *handle);`
    - Initializes analysis context, configures sample buffer for 3/6hr window

- `esp_err_t pressure_tendency_analysis(pressure_tendency_handle_t handle, float sample, pressure_tendency_codes_t *code, float *change);`
    - Feed new sample and analyze tendency over interval

- `esp_err_t pressure_tendency_reset(pressure_tendency_handle_t handle);`
    - Purge samples and reset internal state

- `esp_err_t pressure_tendency_delete(pressure_tendency_handle_t handle);`
    - Free resources

- `const char* pressure_tendency_get_fw_version(void);`
- `int32_t pressure_tendency_get_fw_version_number(void);`

---

## Dependencies

- `<esp_check.h>`
- `"pressure_tendency_version.h"`

---

## References

- [Weather Tendency Explanation](https://en.wikipedia.org/wiki/Pressure_tendency)
- [ESP-IDF Documentation](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/index.html)

---
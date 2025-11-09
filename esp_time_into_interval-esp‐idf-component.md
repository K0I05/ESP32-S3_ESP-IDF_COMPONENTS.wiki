# Time Into Interval ESP-IDF Component (`time_into_interval.h`)

Documentation for the ESP-IDF component for time-based interval scheduling as implemented in [`time_into_interval.h`](https://github.com/K0I05/ESP32-S3_ESP-IDF_COMPONENTS/blob/abe79e3e36b81b1620f355af8c346d16a378e072/components/schedule/esp_time_into_interval/include/time_into_interval.h).

---

## Overview

This driver implements a FreeRTOS task extension for scheduling and conditional execution based on system clock intervals. It provides task synchronization to seconds, minutes, or hours granularity, and can delay tasks or trigger events at intervals with optional offsets, using the system's UNIX epoch time.

- **Supported Interval Types:** Seconds, Minutes, Hours
- **Platform:** ESP-IDF, FreeRTOS (ESP32)
- **Use Case:** Time-based scheduling, periodic task delays, clock-aligned triggers

---

## License

MIT License  
Copyright (c) 2024 Eric Gionet  
See LICENSE for details.

---

## Features

- Interval scheduling by seconds, minutes, or hours
- Period and offset configuration for interval triggers (e.g. fire at 5 min past every hour)
- Timestamp utility functions: get system time in seconds, milliseconds, microseconds (epoch UTC)
- Normalization helpers (convert interval units to seconds/ms)
- Query last/next event times
- Synchronization for periodic execution in FreeRTOS tasks
- `const char*` and int version query for driver

---

## Usage Example

```c
#include "time_into_interval.h"

time_into_interval_config_t config = {
    .name = "5s_timer",
    .interval_type = TIME_INTO_INTERVAL_SEC,
    .interval_period = 5,
    .interval_offset = 0,
};
time_into_interval_handle_t handle;

if (time_into_interval_init(&config, &handle) == ESP_OK) {
    for (;;) {
        if (time_into_interval(handle)) {
            // Event fires every 5 seconds
        }
        time_into_interval_delay(handle); // Delay task until next event
    }
}
```

---

## Macros / Types

### Interval Types

- `TIME_INTO_INTERVAL_SEC` (seconds)
- `TIME_INTO_INTERVAL_MIN` (minutes)
- `TIME_INTO_INTERVAL_HR`  (hours)

### `time_into_interval_config_t`
| Field             | Type           | Description                               |
|-------------------|----------------|-------------------------------------------|
| `name`            | const char *   | Name for the interval timer (max 25 char) |
| `interval_type`   | enum           | Interval granularity (sec/min/hr)         |
| `interval_period` | uint16_t       | Period (must be non-zero)                 |
| `interval_offset` | uint16_t       | Offset (< period, optional)               |

### `time_into_interval_handle_t`
Opaque handle for interval timer context.

---

## API Reference

### Configuration & Initialization

- `esp_err_t time_into_interval_init(const time_into_interval_config_t *, time_into_interval_handle_t *)`

### Event Checking & Task Delay

- `bool time_into_interval(time_into_interval_handle_t handle);`
    - Returns true when the timer interval condition is valid (event fires).

- `esp_err_t time_into_interval_delay(time_into_interval_handle_t handle);`
    - Block/delay task until next scheduled interval/event.

### Time and Interval Utilities

- `esp_err_t time_into_interval_get_interval(time_into_interval_handle_t, time_into_interval_types_t *, uint16_t *)`
- `uint64_t time_into_interval_normalize_interval_to_sec(enum, uint16_t)`
- `uint64_t time_into_interval_normalize_interval_to_msec(enum, uint16_t)`

### Epoch Time Access

- `uint64_t time_into_interval_get_epoch_timestamp(void)`
- `uint64_t time_into_interval_get_epoch_timestamp_msec(void)`
- `uint64_t time_into_interval_get_epoch_timestamp_usec(void)`

### Last/Next Event Query

- `esp_err_t time_into_interval_get_last_event(time_into_interval_handle_t handle, uint64_t *epoch_timestamp)`
- `esp_err_t time_into_interval_get_next_event(time_into_interval_handle_t handle, uint64_t *epoch_timestamp)`

### Handle Management

- `esp_err_t time_into_interval_delete(time_into_interval_handle_t handle);`

### Firmware Version

- `const char* time_into_interval_get_fw_version(void);`
- `int32_t time_into_interval_get_fw_version_number(void);`

---

## Dependencies

- `<esp_err.h>`
- `<freertos/FreeRTOS.h>`
- `"time_into_interval_version.h"`
- `<time.h>`, `<sys/time.h>`

---

## References

- [ESP-IDF FreeRTOS](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/api-reference/system/freertos.html)
- [Example: C timestamp epoch](https://lloydrochester.com/post/c/c-timestamp-epoch/)
- [MIT License Explanation](https://opensource.org/licenses/MIT)

---
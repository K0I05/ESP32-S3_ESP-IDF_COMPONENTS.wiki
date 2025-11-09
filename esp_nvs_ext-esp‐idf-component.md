# NVS Extension Driver (`nvs_ext.h`)

Documentation for the ESP-IDF NVS (Non-Volatile Storage) extension driver as implemented in [`nvs_ext.h`](https://github.com/K0I05/ESP32-S3_ESP-IDF_COMPONENTS/blob/abe79e3e36b81b1620f355af8c346d16a378e072/components/storage/esp_nvs_ext/include/nvs_ext.h).

---

## Overview

This component extends ESP-IDF's built-in NVS capabilities, providing an easy-to-use API for storing and retrieving various data types—such as floats, doubles, integers, strings, and structs—in persistent storage. The goal is to make NVS access both type-safe and simple.

- **Target:** ESP32-S3 (ESP-IDF)
- **Storage:** NVS (Flash, key-value)
- **Author:** Original by Sergey Kupavtsev (see [reference repo](https://github.com/SergeyKupavtsev/nvs_component)); maintained for this component by Eric Gionet.

---

## License

MIT License  
Copyright (c) 2024 Eric Gionet  
See LICENSE for details.

---

## Features

- Type-safe API for storing and retrieving:
  - float, double, int8/16/32/64, uint8/16/32/64
  - strings
  - binary structs
- Easy initialization for NVS storage
- Firmware version query functions

---

## Usage Example

```c
#include "nvs_ext.h"

nvs_init(); // Must be called first

// Save a float
nvs_write_float("my_float", 3.14159f);

// Retrieve the float
float value;
nvs_read_float("my_float", &value);
```

---

## API Reference

### Initialization

- `esp_err_t nvs_init(void);`
    - Initializes NVS subsystem. Call once before any NVS operations.

### Typed Storage Functions

#### Float
- `nvs_write_float(const char *key, float value);`
- `nvs_read_float(const char *key, float *value);`

#### Double
- `nvs_write_double(const char *key, double value);`
- `nvs_read_double(const char *key, double *value);`

#### Unsigned Integers
- `nvs_write_u8(const char *key, uint8_t value);`
- `nvs_read_u8(const char *key, uint8_t *value);`
- `nvs_write_u16(const char *key, uint16_t value);`
- `nvs_read_u16(const char *key, uint16_t *value);`
- `nvs_write_u32(const char *key, uint32_t value);`
- `nvs_read_u32(const char *key, uint32_t *value);`
- `nvs_write_u64(const char *key, uint64_t value);`
- `nvs_read_u64(const char *key, uint64_t *value);`

#### Signed Integers
- `nvs_write_i8(const char *key, int8_t value);`
- `nvs_read_i8(const char *key, int8_t *value);`
- `nvs_write_i16(const char *key, int16_t value);`
- `nvs_read_i16(const char *key, int16_t *value);`
- `nvs_write_i32(const char *key, int32_t value);`
- `nvs_read_i32(const char *key, int32_t *value);`
- `nvs_write_i64(const char *key, int64_t value);`
- `nvs_read_i64(const char *key, int64_t *value);`

#### Strings
- `nvs_write_str(const char *key, const char *str);`
- `nvs_read_str(const char *key, char **str);`

#### Structs
- `nvs_write_struct(const char *key, void *struct, size_t size);`
- `nvs_read_struct(const char *key, void **struct, size_t size);`

### Firmware Version

- `const char* nvs_ext_get_fw_version(void);`
    - Returns firmware version as X.X.X string.
- `int32_t nvs_ext_get_fw_version_number(void);`
    - Returns firmware version as int.

---

## Dependencies

- `<nvs_flash.h>`
- `<nvs.h>`
- `<freertos/FreeRTOS.h>`
- `"nvs_ext_version.h"`

---

## References

- [Sergey Kupavtsev nvs_component](https://github.com/SergeyKupavtsev/nvs_component)
- ESP-IDF [NVS documentation](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/api-reference/storage/nvs_flash.html)

---
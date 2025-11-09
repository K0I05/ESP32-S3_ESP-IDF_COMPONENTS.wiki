# UUID Utility Driver (`uuid.h`)

Documentation for the ESP-IDF UUID utility as implemented in [`uuid.h`](https://github.com/K0I05/ESP32-S3_ESP-IDF_COMPONENTS/blob/abe79e3e36b81b1620f355af8c346d16a378e072/components/utilities/esp_uuid/include/uuid.h).

---

## Overview

This utility implements UUID generation for ESP-IDF in C. It supports both Variant-4 and random UUID formats, offering user-accessible seed control and runtime mode switching for UUID creation in embedded applications.

- **Target:** ESP32-S3 (ESP-IDF)
- **License:** MIT
- **Motivation:** Based on [RobTillaart's UUID](https://github.com/RobTillaart/UUID)

---

## Features

- Variant-4 and random UUID generation (mode selectable)
- Seed control for randomization (variable arg count, default fallback)
- Can return UUID as string, suitable for embedded usage
- Version query functions (string/int)

---

## Usage Example

```c
#include "uuid.h"

uuid_init();
uuid_set_mode(UUID_MODE_VARIANT4);

const char* uuid = uuid_generate();
// Use uuid (e.g. "d29b226d-04b5-e3ae-cd63-e6ec0d5611ab")
```

Set the mode to random:

```c
uuid_set_mode(UUID_MODE_RANDOM);
uuid_seed(2, seedA, seedB);
const char* random_uuid = uuid_generate();
```

---

## Types & Enumerations

### `uuid_modes_t`

- `UUID_MODE_VARIANT4` – Variant 4 UUID (default)
- `UUID_MODE_RANDOM`   – Random UUID

---

## API Reference

- `void uuid_init(void);`
    - Initialize with default hash seed.

- `void uuid_seed(uint8_t size, ...);`
    - Seed the generator with up to two values for additional randomization.

- `void uuid_set_mode(const uuid_modes_t mode);`
    - Switch between variant-4 and random UUID generation.

- `uuid_modes_t uuid_get_mode(void);`
    - Query current generation mode.

- `const char* uuid_generate(void);`
    - Returns a UUID string (e.g. "d29b226d-04b5-e3ae-cd63-e6ec0d5611ab").

### Firmware Version

- `const char* uuid_get_fw_version(void);`
    - Get string-formatted version ("X.X.X")

- `int32_t uuid_get_fw_version_number(void);`
    - Get version as integer

---

## Dependencies

- `<stdint.h>`, `<stdbool.h>`
- `"uuid_version.h"`

---

## References

- Based on [RobTillaart's UUID library](https://github.com/RobTillaart/UUID)
- MIT License

---
# CANMoni re-link object kit

This kit provides the application object code needed to re-link CANMoni with a modified LGPL-covered Arduino-ESP32 framework. It does not contain CANMoni application source code or a firmware image.

The archived package at `releases/1.0.1.17/` corresponds to firmware version `1.0.1.17`. Its ZIP contains `FIRMWARE_VERSION.txt` to identify the matching firmware version. Keep each version in its own directory; add a new directory and a corresponding entry in `third-party-notices.html` for later firmware versions instead of replacing an existing package. New stable and beta firmware publications are rejected unless their matching ZIP, checksum, and version marker are present.

## Contents

- `CANMoniApp.a`: 56 application object files selected from the firmware link map. The unused `images.c.o`, `styles.c.o`, and `telemetry_parser.cpp.o` are omitted.
- `FIRMWARE_VERSION.txt`: firmware version associated with the application objects.
- `include/lv_conf.h`: LVGL build configuration required to compile the third-party libraries.
- `partitions_ota.csv`: partition layout used by the firmware build.
- `src/link_probe.cpp` and `link_app.py`: build-only glue to link the object archive and framework libraries.
- `licenses/` and `THIRD_PARTY_NOTICES.txt`: applicable license texts and notices.

The application object archive includes TooJpeg, a separately licensed third-party component. Its zlib license is included in `licenses/`.

## Build environment

- Board: M5Stack CoreS3 (`m5stack-cores3`)
- PlatformIO Espressif32 platform: 7.1.3
- Arduino-ESP32 source base: 2.0.17 (PlatformIO package `4.20017.260907+sha.dcc1105b`)
- ESP-IDF base: v4.4.7; the linked SDK reports commit `38eeba213aa695aabfd6d89aa9f5078dbe5a94c3`
- Xtensa toolchain: GCC 8.4.0 (`8.4.0+2021r2-patch5`)
- M5Unified: 0.2.16; M5GFX: 0.2.22 (`3944fedcaa7999b3c8943dfce972d804cb6dacc5`); LVGL: 9.5.0

The dependency versions in `platformio.ini` are pinned. To build with a modified Arduino-ESP32 framework, configure PlatformIO to use that framework package in place of its default package, then run:

```text
pio run -e m5stack-cores3
```

This produces a re-linked firmware ELF and binary. The kit does not include the platform toolchain or third-party library source; PlatformIO retrieves the pinned dependencies. The Arduino-ESP32 source is available from the upstream tag linked in `THIRD_PARTY_NOTICES.txt`.

`include/lv_conf.h` is a build configuration header, not application logic. It is included because the LVGL library must be built with the same configuration as the supplied application objects.

The SDK identifies itself as `v4.4.7-dirty`. Its package does not record the exact ESP-IDF library-builder patch revision; the upstream I2S patch is a possible explanation, not a confirmed reconstruction of the exact SDK build.

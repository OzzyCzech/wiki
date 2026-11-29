---
title: Daylight Machines
description: Linear clock with a 24-hour LED progress bar, configurable daily schedules, and ESP32-based hardware.
created: 2026-11-29
updated: 2026-11-29
---

Daylight Machines is a Copenhagen-based project by engineer Johannes, who designs and assembles physical information displays. Its **Linear clock** visualizes how much of the day has passed and how much remains.

## Linear clock

The display divides 24 hours into **48 segments**, each representing 30 minutes. Segments gradually illuminate from left to right; a partially lit segment indicates progress through the current half-hour.

- **Display modes:** fixed color, gradient, monochrome, and Calm mode, which highlights the current hour.
- **Daily schedule:** configurable colored blocks for activities such as work, sleep, and leisure.
- **Sunrise/sunset:** calculates daylight and nighttime from the configured location and date.
- **Reminders:** visual markers and a countdown timer.
- **Controls and power:** three rear buttons and USB-C power.

## Customization

The hardware uses an **ESP32**, individually controlled RGB LEDs, a dedicated real-time clock chip, and a 3D-printed enclosure. USB-C also provides a serial connection for custom programs and visualizations.

The maker describes Wi-Fi and Bluetooth as options for custom development. Calendar, weather, and stock-data displays are suggested extensions, rather than documented built-in integrations.

## Related

- [ESP32-S3 N16R8 with a round display](../iot/esp32-s3-n16r8) — a development board for DIY clocks and information displays.

## Sources

- [Daylight Machines](https://daylightmachines.com/) — project and maker background.
- [The Linear clock](https://daylightmachines.com/products/linear-clock/) — features, controls, reminders, and power.
- [How the linear clock works](https://daylightmachines.com/blog/how-linear-clock-works/) — time display, electronics, and customization.
- [Different clock faces](https://daylightmachines.com/blog/clock-faces/) — display modes and schedule configuration.

Sources accessed 2026-11-29.

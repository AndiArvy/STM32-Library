# STM32 Library Collection

[![GitHub Sponsors](https://img.shields.io/badge/GitHub%20Sponsors-AndiArvy-ea4aaa?logo=githubsponsors)](https://github.com/sponsors/AndiArvy)

Standalone STM32 libraries maintained by AndiArvy. Each repository includes its integration guide, C sources, examples of use, and applicable license notices.

| Library repository | Interface | Purpose |
| --- | --- | --- |
| [AH100B](https://github.com/AndiArvy/AH100B) | UART | AH100B compass frame decoder for STM32 |
| [AHT10](https://github.com/AndiArvy/AHT10) | HAL I2C | AHT10 temperature and humidity driver for STM32 |
| [CRSF Decoder](https://github.com/AndiArvy/crsf_decoder) | UART | CRSF RC channels and link-statistics decoder for STM32 |
| [LoRa](https://github.com/AndiArvy/LoRa) | HAL SPI | SX127x LoRa radio driver for STM32 |
| [MAX7219](https://github.com/AndiArvy/MAX7219) | HAL SPI | MAX7219 LED matrix graphics library and STM32CubeMX demo |
| [SSD1306 OLED](https://github.com/AndiArvy/oled_SSD1306) | HAL I2C | SSD1306 OLED graphics and fonts for STM32 |
| [S.Bus Decoder](https://github.com/AndiArvy/sbus_decoder) | UART | S.Bus RC channels and failsafe decoder for STM32 |
| [SoftUART](https://github.com/AndiArvy/softuart) | GPIO and timer | Timer-driven software UART for STM32 |
| [TL740D](https://github.com/AndiArvy/TL740D) | UART | RION TL740D 9-axis UART decoder for STM32 |
| [UDP Client RTOS](https://github.com/AndiArvy/udpClientRTOS) | lwIP and CMSIS-RTOS2 | Queued IPv4 UDP client for STM32 and FreeRTOS |
| [VESC CAN](https://github.com/AndiArvy/vesc_can) | HAL bxCAN | VESC CAN status telemetry decoder for STM32 |

## Get started

Open the repository for your device or protocol and follow its README. Each guide lists the source files, required peripherals, and a starting example. For example, clone the AHT10 driver with GitHub CLI:

~~~sh
gh repo clone AndiArvy/AHT10
~~~

## Licensing and support

Keep the license and attribution files from the libraries you use. Each repository's README describes its license terms and includes a sponsor link.

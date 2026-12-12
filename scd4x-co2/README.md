# SCD4x CO2 Sensor

ESPHome configuration for a Wemos/LOLIN D1 Mini (ESP8266) with a Sensirion SCD4x
CO2 sensor (SCD40/SCD41) and a small SSD1306 OLED display, reporting over MQTT
with WiFi fallback support.

## Features

- **CO2 Monitoring**: Measures CO2 (ppm), temperature, and humidity
- **OLED Display**: Shows CO2 with an air quality rating, plus temperature and humidity
- **MQTT Integration**: Publishes readings with Home Assistant discovery
- **WiFi Fallback**: Automatic Soft AP mode when WiFi is unavailable
- **OTA Updates**: Over-the-air firmware updates
- **Captive Portal**: Easy configuration in AP mode

## Hardware Requirements

- LOLIN (Wemos) D1 Mini ESP8266 board
- Sensirion SCD4x sensor (SCD40 or SCD41), I2C interface
- 0.96" SSD1306 128x64 OLED, I2C interface (address 0x3C)
- Power supply

### Wiring (I2C)

Both devices share the same I2C bus; connect them in parallel.

| SCD4x / OLED pin | D1 Mini pin |
|------------------|-------------|
| VCC (3.3V)       | 3V3         |
| GND              | GND         |
| SDA              | D2 (GPIO4)  |
| SCL              | D1 (GPIO5)  |

> **Power both devices from 3V3, not 5V.** Many SCD4x breakout boards pull
> SDA/SCL up to their supply voltage, so powering them from 5V puts 5V on the
> ESP8266's 3.3V GPIO pins. You can check by measuring SDA/SCL to GND while
> powered: it should read ~3.3V. The D1 Mini's 3.3V regulator easily supplies
> both the sensor and the OLED.

## Setup

1. **Copy secrets file**:
   ```bash
   cp secrets.yaml.example secrets.yaml
   ```

2. **Edit secrets.yaml** with your credentials:
   - WiFi SSID and password
   - MQTT broker IP, port, username, and password
   - OTA password

3. **Compile and upload**:
   ```bash
   esphome run scd4x-co2.yaml
   ```

## Configuration Details

### Sensor
- **Platform**: `scd4x` (SCD40/SCD41)
- **Interface**: I2C at 100kHz — SDA on GPIO4 (D2), SCL on GPIO5 (D1)
- **Readings**: CO2 (ppm), temperature (°C), humidity (%)
- **Update Interval**: 20s
- **Watchdog**: if no CO2 reading arrives for 3 minutes, the device reboots
  itself (recovers from the sensor missing its start command after a USB reset)
- **Temperature offset**: 13°C, calibrated against a room thermometer to
  cancel heat from the ESP8266. The sensor uses it to correct humidity too.
  Re-calibrate if you move the sensor or change the enclosure
- **Automatic Self-Calibration (ASC)**: enabled by default — only effective if
  the sensor regularly sees fresh outdoor air (~400 ppm). Disable it in the YAML
  for enclosed spaces to avoid drift.

### Display
- **Platform**: `ssd1306_i2c`, model `SSD1306 128x64`, address `0x3C`
- **Layout**: WiFi status and CO2 rating (top), large CO2 ppm value (middle),
  temperature, "ppm" label and humidity (bottom)
- **WiFi status**: `WiFi` when connected, `AP mode` when the fallback hotspot
  is running, `No WiFi` while connecting
- **Rating thresholds**: Good < 800, Fair < 1200, Poor < 2000, Bad ≥ 2000 ppm
- **Refresh**: every 5s. Shows `---` until the first reading arrives.
- Fonts (Roboto) are downloaded from Google Fonts at compile time
- Using a different panel? Change `model` (e.g. `SSD1306 128x32`,
  `SSD1306 64x48` for the Wemos OLED shield, or `SH1106 128x64` for 1.3"
  displays) and adjust the layout coordinates if needed

### WiFi Behavior
- Attempts to connect to the configured WiFi network
- If connection fails, starts Soft AP mode
- **AP SSID**: "SCD4x-CO2 Fallback"
- **Captive Portal**: Enabled for easy reconfiguration

## Troubleshooting

- If WiFi doesn't connect, the device starts a hotspot named "SCD4x-CO2 Fallback"
- Connect to this hotspot and navigate to 192.168.4.1 for configuration
- Use `i2c: scan: true` logs to confirm the sensor is detected (default address 0x62)
  and the OLED (usually 0x3C, sometimes 0x3D)
- Check logs via serial monitor for debugging information

> Copied from the cabin instance's `/config/esphome/README_water_pump.md` on 2026-12-14. The cabin may have changed since.

# Water Pump Controller

## Overview

This ESPHome configuration controls a well water pump using an ESP8266-based relay module. The device provides remote control and monitoring capabilities for the water pump system while preserving the pump's last known state across normal power failures.

## Hardware Requirements

- **ESP8266 Module**: ESP-01 with 1MB flash memory
- **Relay Module**: Single channel relay capable of handling pump load
- **Push Button**: Physical button for manual control (GPIO13)
- **Status LED**: Blue LED for WiFi connection indication (GPIO02)

## Pin Configuration

| GPIO Pin | Function | Description |
| -------- | -------- | ----------- |
| GPIO13 | Button Input | Physical push button for manual pump control |
| GPIO15 | Relay Output | Controls the water pump relay |
| GPIO02 | Status LED | Blue LED (inverted logic) for WiFi status |

## Features

### Core Functionality

- **Remote Control**: Turn water pump on/off via Home Assistant or web interface
- **Manual Control**: Physical button for local pump operation
- **State Persistence**: Maintains pump state across power cycles; defaults OFF only if no saved state is available
- **WiFi Status**: Visual indication of network connectivity
- **Web Interface**: Built-in web server for direct device access

### Safety Features

- **Safe Unknown State**: Pump defaults OFF if no prior state can be restored
- **State Restoration**: Restores the last known pump state after normal power loss
- **Manual Control**: Physical button toggles the same `Power` relay state shown on the web UI

## Network Configuration

The device connects to WiFi networks defined in the `secrets.yaml` file:

- Primary network: `wifi_ssid_1` / `wifi_password_1`
- Backup network: `wifi_ssid_2` / `wifi_password_2`

## Installation

### Prerequisites

1. ESPHome installed and configured
2. `secrets.yaml` file with WiFi credentials and API key
3. ESP8266 flashed with ESPHome firmware

### Deployment Steps

1. **Prepare secrets file**: Ensure `secrets.yaml` contains required credentials
2. **Compile firmware**: `esphome compile water-pump.yaml`
3. **Upload firmware**: `esphome upload water-pump.yaml`
4. **Add to Home Assistant**: Device should auto-discover via ESPHome integration

## Usage

### Home Assistant Integration

Once added to Home Assistant, the device exposes:

- **Switch Entity**: `switch.waterpump_power` - Controls pump on/off
- **Binary Sensor**: `binary_sensor.waterpump_powerbutton` - Device status
- **Diagnostic**: WiFi signal strength and connection status

### Manual Operation

- **Physical Button**: Press the button connected to GPIO13 to toggle pump state
- **Web Interface**: Access device IP address in browser for direct control

### Power vs Status

| Control / sensor | Meaning |
| ---------------- | ------- |
| **Power** (`switch.waterpump_power`) | Pump relay commanded state; should match whether the pump is actually running |
| **Status** (`binary_sensor.water_pump_water_pump_status`) | ESP device online (connectivity), not pump ON/OFF |

If **Power** and the real pump state disagree after this firmware, the relay wiring or board type may differ from the active-low assumption.

### Status Indicators

- **Solid Red LED**: Pump relay ON
- **Solid Blue LED**: WiFi connected and operational
- **Blinking Blue LED**: WiFi disconnected (500ms on/off cycle)

## Safety Considerations

### Power Cycle Behavior

- **Normal Power Failure**: Pump restores its last known ON/OFF state from flash
- **Unknown State**: Pump defaults OFF if no saved state is available
- **Manual Override**: Physical button always functional regardless of network status

### Seasonal Startup Caution

- If the pump was ON when the breaker was turned off, it can restore ON when the breaker is turned back on.
- Before seasonal startup, confirm filters are installed, valves are set correctly, and the water closet is ready for pump operation.
- For seasonal shutdown, use the Home Assistant water system mode or manually turn the pump OFF before turning off the breaker.

### Electrical Safety

- Ensure proper electrical isolation between low-voltage ESP8266 and high-voltage pump circuits
- Use appropriate relay ratings for pump motor load
- Install proper circuit protection (fuses/breakers) for pump circuit

## Troubleshooting

### Common Issues

1. **Device Not Responding**
   - Check WiFi credentials in secrets.yaml
   - Verify network connectivity
   - Check power supply to ESP8266

2. **Pump Not Operating**
   - Verify relay wiring and power
   - Check pump circuit breakers/fuses
   - Test manual button operation

3. **WiFi Connection Issues**
   - Verify network credentials
   - Check signal strength at installation location
   - Ensure networks are available and accessible

### LED Status Meanings

- **Solid Blue**: Normal operation, WiFi connected
- **Blinking Blue**: WiFi connection lost, attempting reconnection
- **No LED**: Power issue or device failure

## Configuration Files

- **Main Config**: `water-pump.yaml`
- **Secrets**: `secrets.yaml` (WiFi credentials and API keys)

## Technical Specifications

- **Platform**: ESP8266 (ESP-01 1MB)
- **Flash Restore**: Enabled for last-state pump persistence
- **Web Server**: Port 80
- **API**: Encrypted communication with Home Assistant
- **OTA Updates**: Supported via ESPHome platform

## Maintenance

- **Regular Checks**: Verify LED status and pump operation
- **Network Updates**: Update WiFi credentials in secrets.yaml as needed
- **Firmware Updates**: Use ESPHome OTA for remote updates
- **Physical Inspection**: Periodically check connections and relay operation

## Support

For issues or questions:

1. Check ESPHome logs: `esphome logs water-pump.yaml`
2. Verify Home Assistant integration status
3. Test manual button operation for hardware verification

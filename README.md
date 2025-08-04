# ESPHome Irrigation Control System

An intelligent irrigation control system built with ESPHome and Home Assistant integration. This project provides automated control for 6 irrigation zones with pump monitoring, water level detection, and advanced safety features.

## Features

- **6 Zone Control**: Independent control of 6 irrigation zones with automatic valve management
- **Smart Pump Management**: Automatic pump control with power consumption monitoring
- **Water Level Protection**: Low water level detection to prevent pump damage
- **Power Monitoring**: Real-time pump power consumption tracking to detect failures
- **Safety Interlocks**: Only one zone can operate at a time to maintain water pressure
- **Home Assistant Integration**: Full control and monitoring through Home Assistant
- **Fail-Safe Design**: All valves default to closed state on power loss or reboot
- **Status Display**: Optional LCD display for local status monitoring

## Hardware Components

### Required Components

1. **ESP32 Development Board** (ESP32-WROOM-32 or similar)
   - Main controller running ESPHome firmware

2. **PCF8574 I2C GPIO Expander**
   - I2C Address: 0x20
   - Controls 8 relay outputs (6 zones + 1 main valve)
   - Connected via I2C (SDA: GPIO21, SCL: GPIO22)

3. **PZEM-004T Power Meter Module**
   - Monitors pump power consumption via Modbus
   - Connected via UART (RX: GPIO16, TX: GPIO17)
   - Detects pump failures when power is outside 1900-2800W range

4. **8-Channel Relay Module**
   - Controls valves and pump
   - Connected to PCF8574 outputs

5. **Water Level Sensor**
   - Connected to GPIO5 with internal pullup
   - Prevents pump operation when water level is low

6. **24VAC Irrigation Valves** (6 units)
   - Standard irrigation solenoid valves
   - One for each zone

7. **Main/Master Valve**
   - Controls water flow to all zones
   - Connected to PCF8574 pin 7

8. **Water Pump**
   - Controlled via relay on GPIO18
   - Monitored by PZEM-004T

### Optional Components

9. **LCD Display (16x2)**
   - I2C LCD with PCF8574 backpack
   - I2C Address: 0x27
   - Shows system status and valve states

## Pin Connections

| Component | Pin/Connection | Description |
|-----------|---------------|-------------|
| PCF8574 SDA | GPIO21 | I2C Data |
| PCF8574 SCL | GPIO22 | I2C Clock |
| PCF8574 Pin 0-5 | Zone Valves 1-6 | Via relay module |
| PCF8574 Pin 7 | Main Valve | Via relay module |
| PZEM-004T RX | GPIO16 | Power meter UART |
| PZEM-004T TX | GPIO17 | Power meter UART |
| Pump Relay | GPIO18 | Direct pump control |
| Water Level Sensor | GPIO5 | Low water detection |

## Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/esphome-irrigation-control.git
   cd esphome-irrigation-control
   ```

2. **Create secrets file**
   ```bash
   cp secrets.yaml.example secrets.yaml
   ```

3. **Edit secrets.yaml** with your configuration:
   ```yaml
   wifi_ssid: "your_wifi_name"
   wifi_password: "your_wifi_password"
   fallback_ap_password: "fallback_ap_password"
   encryption_key: "<generated_key>"
   ota_key: "your_ota_password"
   ```

4. **Generate encryption key**
   ```bash
   openssl rand -base64 32
   ```

5. **Install ESPHome**
   ```bash
   pip install esphome
   ```

6. **Compile and upload firmware**
   ```bash
   # First time upload via USB
   esphome upload configuration.yml --device /dev/ttyUSB0
   
   # Subsequent updates via OTA
   esphome upload configuration.yml
   ```

## Configuration

### Power Monitoring Thresholds

The pump power monitoring can be adjusted in `packages/pump.pkg/main.yaml`:

```yaml
substitutions:
  min_power: "1900"  # Minimum expected power (W)
  max_power: "2800"  # Maximum expected power (W)
```

### Adding/Removing Zones

Zones are configured in `configuration.yml`. To modify:

1. Add/remove zone packages in the packages section
2. Update the `turn_off` script to include/exclude zones
3. Ensure PCF8574 pin assignments don't conflict

## Safety Features

1. **Automatic Pump Protection**
   - 40-second startup grace period for pump stabilization
   - Automatic shutdown if power consumption is out of range for 3 consecutive readings
   - Prevents dry running and overload conditions

2. **Water Level Protection**
   - Pump stops immediately when low water level is detected
   - All valves close automatically
   - System prevents zone activation when water is low

3. **Valve Interlocking**
   - Only one zone can be active at a time
   - Automatic closure of other zones when a new zone is activated
   - Sequential operation: Valve opens → Pump starts → Pump stops → Valve closes

4. **Fail-Safe Boot**
   - All valves and pump default to OFF state on boot
   - Prevents water waste in case of power failures

## Home Assistant Integration

The system automatically integrates with Home Assistant, providing:

- Individual zone switches
- Pump power monitoring sensors (voltage, current, power, energy)
- Water level sensor status
- System diagnostics and logging

## Troubleshooting

### View Logs
```bash
esphome logs configuration.yml
```

### Common Issues

1. **Pump not starting**
   - Check water level sensor
   - Verify pump power connections
   - Check PZEM-004T wiring

2. **Zone not activating**
   - Ensure only one zone is active
   - Check PCF8574 I2C connection
   - Verify relay module power

3. **Power monitoring errors**
   - Confirm UART connections
   - Check PZEM-004T power supply
   - Verify Modbus communication

## Contributing

Contributions are welcome! Please feel free to submit issues or pull requests.

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Acknowledgments

- Built with [ESPHome](https://esphome.io/)
- Designed for [Home Assistant](https://www.home-assistant.io/) integration
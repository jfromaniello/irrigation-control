# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview
This is an ESPHome-based irrigation control system that manages water pumps and multiple irrigation zones using an ESP32 microcontroller. The system includes power monitoring, water level sensing, and fail-safe mechanisms.

## Key Architecture Components

### Hardware Integration
- **ESP32** board (esp32dev) as the main controller
- **PCF8574** I2C expander (address 0x20) for controlling valves
- **PZEM-004T** power meter for pump monitoring via Modbus/UART
- **Water level sensor** on GPIO5 for tank level detection
- **LCD display** (16x2) via I2C for status display (optional)

### Package Structure
The project uses ESPHome's package system to modularize functionality:
- `pump.pkg/` - Pump control with power monitoring and safety features
- `valve.pkg/` - Template for individual zone valves (parameterized)
- `main_valve.pkg/` - Master valve control
- `fill.pkg/` - Tank fill control based on water level sensor
- `display.pkg/` - LCD display integration (currently commented out)

### Safety Features
1. **Pump protection**: Monitors power consumption (1900W-2800W range) with 40-second startup grace period
2. **Low water cutoff**: Automatically stops pump when water level is low
3. **Valve interlocking**: Only one zone can be active at a time
4. **Sequential operation**: Pump starts after valve opens, stops before valve closes

## Development Commands

### Building and Uploading
```bash
# Validate configuration
esphome config configuration.yml

# Compile firmware
esphome compile configuration.yml

# Upload to device (OTA)
esphome upload configuration.yml

# Upload via USB (initial flash)
esphome upload configuration.yml --device /dev/ttyUSB0

# View logs
esphome logs configuration.yml
```

### Testing Changes
```bash
# Run in dashboard mode for web interface
esphome dashboard .

# Clean build files
esphome clean configuration.yml
```

## Code Organization

### Valve Control Pattern
Each zone (1-6) uses the same `valve.pkg/main.yaml` template with a `valve_id` parameter. The template creates:
- Internal GPIO switch (`zone${valve_id}_int`) connected to PCF8574
- Public template switch (`zone${valve_id}`) with safety logic
- Automatic pump and main valve coordination

### Global Scripts
The `turn_off` script in `configuration.yml:50-71` handles closing all valves except the one being activated, ensuring mutual exclusion.

### State Management
- All switches use `restore_mode: ALWAYS_OFF` for safety on boot
- Boot priority 600 ensures proper initialization order
- Global variables track pump issues and system state

## Important Configuration Files
- `secrets.yaml` - Contains WiFi credentials, API keys (copy from `secrets.yaml.example`)
- `configuration.yml` - Main ESPHome configuration and package imports
- Individual package YAML files define modular functionality

## Common Tasks

### Adding a New Zone
1. Add package include in `configuration.yml` with unique `valve_id`
2. Ensure PCF8574 pin number matches the `valve_id`
3. Update the `turn_off` script to include the new zone

### Modifying Pump Power Thresholds
Edit `packages/pump.pkg/main.yaml:14-15` substitutions:
```yaml
substitutions:
  min_power: "1900"  # Minimum expected power in watts
  max_power: "2800"  # Maximum expected power in watts
```

### Debugging
- Set logger level to DEBUG in `configuration.yml:8`
- Monitor specific components by adjusting log levels
- Use `esphome logs` to view real-time debug output
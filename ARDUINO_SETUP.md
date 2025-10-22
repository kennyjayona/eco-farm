# Arduino Setup with PlatformIO

## Issues Fixed in Your Original Code

1. **Missing DHT Library**: Your original code had a manual DHT implementation that was incomplete
2. **Wrong Analog Pin**: A10 doesn't exist on Arduino Uno (only A0-A5)
3. **COM Port Typo**: "COM3cm" should be "COM3"
4. **No Proper Library Management**: PlatformIO handles this automatically

## Hardware Requirements

- Arduino Mega 2560 R3 (recommended) or Uno/Nano/ESP32
- DHT22 Temperature & Humidity Sensor
- Soil Moisture Sensor (Analog)
- 10kΩ pull-up resistor
- Breadboard and jumper wires

## Wiring Diagram

### DHT22 Sensor
```
DHT22 Pin 1 (VCC)  → Arduino 5V
DHT22 Pin 2 (DATA) → Arduino Digital Pin 2
DHT22 Pin 3 (NC)   → Not connected
DHT22 Pin 4 (GND)  → Arduino GND
10kΩ resistor between VCC and DATA pins
```

### Soil Moisture Sensor
```
Sensor VCC → Arduino 5V
Sensor GND → Arduino GND
Sensor A0  → Arduino Analog Pin A10 (Mega 2560 has A0-A15)
```

## Installation Steps

### 1. Install PlatformIO
```bash
# Option 1: Via pip
pip install platformio

# Option 2: Install PlatformIO IDE extension in VS Code
```

### 2. Setup Project
```bash
# Run the setup script
setup_platformio.bat

# Or manually:
pio project init
```

### 3. Build and Upload
```bash
# For Arduino Mega 2560 (your board)
pio run -e megaatmega2560 -t upload

# For Arduino Uno
pio run -e uno -t upload

# For ESP32
pio run -e esp32 -t upload
```

### 4. Monitor Serial Output
```bash
pio device monitor
```

## Configuration

### Find Your COM Port
1. Open Device Manager (Windows)
2. Look under "Ports (COM & LPT)"
3. Note your Arduino's COM port (e.g., COM3, COM4)
4. Update `ARDUINO_PORT` in `arduino_bridge.py`

### Calibrate Soil Sensor
1. Insert sensor in completely dry soil
2. Note the raw value in serial monitor
3. Insert sensor in wet soil
4. Note the raw value
5. Update `SOIL_WET` and `SOIL_DRY` constants in `src/main.cpp`

## Expected Output
```
Temp: 24.5 °C | Humidity: 65.2 % | Soil Moisture: 45 %
```

## Troubleshooting

### DHT22 Issues
- Check wiring connections
- Ensure 10kΩ pull-up resistor is connected
- Wait 2 seconds after power-on for sensor to stabilize

### Soil Sensor Issues
- Check if sensor is properly inserted in soil
- Verify analog pin connection (A0)
- Calibrate wet/dry values for your specific sensor

### Serial Communication Issues
- Verify correct COM port in Python bridge
- Check baud rate matches (9600)
- Ensure Arduino is properly connected via USB

### Upload Issues
- Check if correct board is selected in platformio.ini
- Verify USB cable supports data transfer (not just power)
- Try different USB port
- Press reset button on Arduino before upload

## Next Steps

1. Upload the Arduino code using PlatformIO
2. Start the Python bridge: `python arduino_bridge.py`
3. Test the web interface at `http://127.0.0.1:5000`
4. Check sensor data in your PHP dashboard
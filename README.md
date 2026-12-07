# EV-Thermal-Guard
ESP32-based Smart EV Battery Temperature Monitoring and Automatic Cooling System using DS18B20, OLED display, and MOSFET-controlled cooling fan.   Features Blynk IoT remote monitoring, manual fan control, adjustable temperature thresholds, and sensor error detection.
 
 EV ThermalGuard is an ESP32-based IoT project designed to monitor electric vehicle battery temperature and provide automatic cooling control.

The system uses a DS18B20 temperature sensor to measure temperature continuously and an SSD1306 OLED display to show real-time temperature readings, target temperature, and fan status.

An automatic cooling mechanism controls a 12V cooling fan through a MOSFET based on a configurable temperature threshold. Red and green LEDs indicate the system status, while physical UP and DOWN buttons allow users to adjust the temperature threshold.

The project also integrates Blynk IoT for remote temperature monitoring and manual fan control through a mobile application. ESP32 Preferences storage saves the configured temperature threshold even after restarting the device.

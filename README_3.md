# IoT Smart Home Automation using ESP32

Control a light and a fan (shown with LEDs) from a web dashboard. UpStartInterns Task 04, built for Wokwi simulation.

## Architecture
![System diagram](system_diagram.png)

The dashboard and ESP32 exchange messages through the public HiveMQ MQTT broker.

## Components
ESP32 DevKit, 2 LEDs (GPIO 26 light, GPIO 27 fan), two 220 ohm resistors, jumper wires.

## Run in Wokwi
1. Create an ESP32 project. Paste `Smart_Home_Automation.ino` into `sketch.ino`.
2. Replace `diagram.json`.
3. Add a file `config.h` using `config.example.h`, and set a unique `TOPIC_PREFIX`.
4. Add the `PubSubClient` library.
5. Start the simulation, open `dashboard.html`, enter the same prefix and click Connect.

## Power supply
A real board is powered by 5 V through USB. Its onboard regulator supplies 3.3 V to the ESP32. The GPIO pins drive the LEDs at 3.3 V through 220 ohm resistors. In Wokwi, power is simulated. Real fans or mains lamps must not be connected to GPIO pins; they need a suitably rated, isolated driver.

## WiFi reconnection
If WiFi drops, the ESP32 retries every 10 seconds, then reconnects to the broker and publishes its states again. The broker marks the device offline through MQTT Last Will. Type `drop` in the Serial Monitor to test this.

## Secrets
WiFi details and the topic prefix are in `config.h`, which is listed in `.gitignore`. Only `config.example.h` is published.

## Limitation
The public broker has no login, and the ESP32 link is not encrypted, so anyone who learns the prefix can control the demo. A real home system needs a private broker with authentication and TLS.

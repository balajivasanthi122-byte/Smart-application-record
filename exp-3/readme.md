## EXPERIMENT 4: Temperature and humidity monitoring using DHT11

### Aim
To interface a DHT11 sensor with Arduino/ESP32 and display temperature and humidity values.

### Learning Objectives
- Understand sensor data acquisition.
- Read temperature and relative humidity.
- Apply a threshold for high-temperature indication.

### Required Components / Software
- Arduino Uno or ESP32
- DHT11 module
- 10kOhm pull-up if required by bare sensor
- LED
- Buzzer (optional)
- Breadboard

### Theory
DHT11 is a digital temperature/humidity sensor that sends measured values through a digital communication sequence. It is convenient for teaching data acquisition but is comparatively slow and should not be polled excessively. The same experiment can be extended to DHT22 for a wider measurement range.

### Connection / Tag Table
| Point | Connection / Tag | Purpose |
| :--- | :--- | :--- |
| VCC | DHT11 VCC -> 3.3 V or 5 V according to module/sensor specification | Power |
| DATA | DHT11 DATA -> Arduino D7 / ESP32 GPIO 18 | Digital signal |
| GND | DHT11 GND -> GND | Common reference |
| Alarm LED | D8 -> resistor -> LED -> GND | High-temp indication |

### Procedure
1. Install the DHT sensor library supported by the lab environment.
2. Wire the DHT11 and LED.
3. Upload the program.
4. Open Serial Monitor at 115200 baud.
5. Verify stable readings.
6. Change the temperature threshold and observe the alarm output.

### Program / Logic
```cpp
// DHT11 example for Arduino / ESP32
#include <DHT.h>
#define DHTPIN 7
#define DHTTYPE DHT11
#define LED_PIN 8
#define TEMP_LIMIT 30.0

DHT dht(DHTPIN, DHTTYPE);

void setup() {
  Serial.begin(115200);
  pinMode(LED_PIN, OUTPUT);
  dht.begin();
}

void loop() {
  float h = dht.readHumidity();
  float t = dht.readTemperature();
  if (isnan(h) || isnan(t)) {
    Serial.println("Sensor read failed");
    delay(2000);
    return;
  }
  Serial.print("Temperature: "); Serial.print(t); Serial.println(" C");
  Serial.print("Humidity: "); Serial.print(h); Serial.println(" %");
  digitalWrite(LED_PIN, t >= TEMP_LIMIT ? HIGH : LOW);
  delay(2500);
}
```

### Expected Output
<img width="601" height="707" alt="Screenshot 2026-12-21 175856" src="https://github.com/user-attachments/assets/0499a280-557e-4889-8433-8b3e09754bda" />


### Result
The DHT11 values are acquired successfully and the threshold alarm responds correctly.

<!-- Scroll to page 23 for Viva Questions, Troubleshooting, and Extension Activity -->

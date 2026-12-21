## EXPERIMENT 12: MQTT broker setup and ESP32 publish/subscribe

### Aim
To configure an MQTT broker and demonstrate publish/subscribe messaging between an ESP32 and a client.

### Learning Objectives
- Understand broker, publisher, subscriber and topic.
- Publish sensor data.
- Subscribe to a command topic.
- Test QoS at a conceptual level.

### Required Components / Software
- ESP32
- Wi-Fi access point
- MQTT broker such as Mosquitto or a lab-hosted broker
- MQTT client tool / MQTT Explorer (optional)
- DHT11 or potentiometer

### Theory
MQTT is a lightweight publish/subscribe messaging standard. Devices publish messages to topics and subscribers receive matching topics through a broker. MQTT 5 and MQTT 3.1.1 are standardized by OASIS. For teaching, a local broker is preferable because it avoids exposing credentials or devices to an external service.

### Connection / Tag Table
| Point | Connection / Tag | Purpose |
| :--- | :--- | :--- |
| Topic 1 | lab/esp32/temperature | Sensor value |
| Topic 2 | lab/esp32/humidity | Sensor value |
| Topic 3 | lab/esp32/led/cmd | Control command: ON/OFF |

### Procedure
1. Install and start the selected MQTT broker.
2. Create a test user if authentication is enabled.
3. Verify the broker with an MQTT client.
4. Install the ESP32 MQTT library selected for the lab.
5. Enter Wi-Fi and broker details in the sketch.
6. Publish a temperature value and subscribe to an LED command topic.

### Program / Logic
```cpp
// ESP32 MQTT example using PubSubClient
#include <WiFi.h>
#include <PubSubClient.h>

const char* WIFI_SSID = "YOUR_WIFI";
const char* WIFI_PASS = "YOUR_PASSWORD";
const char* BROKER = "192.168.1.10"; // Replace with broker IP
const int LED_PIN = 2;

WiFiClient net;
PubSubClient mqtt(net);

void callback(char* topic, byte* payload, unsigned int length) {
  String msg;
  for (unsigned int i = 0; i < length; i++) msg += (char)payload[i];
  if (String(topic) == "lab/esp32/led/cmd") {
    digitalWrite(LED_PIN, msg == "ON" ? HIGH : LOW);
  }
}

void connectWiFi() {
  WiFi.begin(WIFI_SSID, WIFI_PASS);
  while (WiFi.status() != WL_CONNECTED) delay(300);
}

void connectMQTT() {
  while (!mqtt.connected()) {
    String id = "ESP32-" + String((uint32_t)ESP.getEfuseMac(), HEX);
    if (mqtt.connect(id.c_str())) {
      mqtt.subscribe("lab/esp32/led/cmd");
    } else {
      delay(2000);
    }
  }
}

void setup() {
  pinMode(LED_PIN, OUTPUT);
  Serial.begin(115200);
  connectWiFi();
  mqtt.setServer(BROKER, 1883);
  mqtt.setCallback(callback);
}

void loop() {
  if (!mqtt.connected()) connectMQTT();
  mqtt.loop();
  static unsigned long t0 = 0;
  if (millis() - t0 > 5000) {
    t0 = millis();
    int value = analogRead(34); // Change to a valid ADC pin on your board
    char payload[16];
    snprintf(payload, sizeof(payload), "%d", value);
    mqtt.publish("lab/esp32/analog", payload);
  }
}
```

### Expected Output
<img width="606" height="831" alt="Screenshot 2026-12-21 183526" src="https://github.com/user-attachments/assets/d640c1d9-46a7-4c53-a93a-0b6e73c378b4" />


### Observation Table
| Test | Topic | Direction | Payload | Result |
| :--- | :--- | :--- | :--- | :--- |
| 1 | lab/esp32/analog | ESP32 -> Broker | | |
| 2 | lab/esp32/led/cmd | Client -> ESP32 | ON | |
| 3 | lab/esp32/led/cmd | Client -> ESP32 | OFF | |
| 4 | | | | |

### Result
MQTT publish/subscribe communication between ESP32 and a broker/client is demonstrated.

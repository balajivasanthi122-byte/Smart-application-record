## EXPERIMENT 17: Smart factory machine monitoring prototype

### Aim
To develop a smart manufacturing cell that counts production, monitors machine status and displays live performance data.

### Learning Objectives
- Create a production counter.
- Calculate RUN/STOP status from data or a heartbeat.
- Publish machine data to MQTT.
- Visualize counts and status in Node-RED.

### Required Components / Software
- ESP32/Arduino or PLC simulator
- IR/proximity sensor
- Push button for machine RUN simulation
- Buzzer/LED
- MQTT broker
- Node-RED

### Theory
Factory monitoring combines three layers: control/data acquisition at the machine, transport/edge processing, and visualization/storage. A production counter increments on a valid product-detection edge. Machine status can be derived from a dedicated run signal or from heartbeat freshness. A downtime rule should use timestamps rather than simply resetting the live value.

### Connection / Tag Table
| Point | Connection / Tag | Purpose |
| :--- | :--- | :--- |
| Product sensor | IR/proximity output -> ESP32 GPIO 27 | Count input |
| Run signal | Push button/simulated PLC bit -> GPIO 14 | Machine running |
| Fault | Push button/simulated PLC bit -> GPIO 12 | Fault state |
| MQTT | Wi-Fi connection | `machine/count`, `machine/status`, `machine/fault` |

### Procedure
1. Detect a product edge and increment count only once.
2. Track last Heartbeat/last Data Time locally or in Node-RED.
3. Publish count/status every 1 second.
4. In Node-RED, compute status: `RUNNING`, `IDLE` or `DOWN` according to lab thresholds.
5. Display count, status, last update and fault state.
6. Record a short downtime event and verify its duration does not reset simply because the live dashboard is refreshed.

### Program / Logic
```cpp
// Core counting logic for ESP32/Arduino
const int PRODUCT_SENSOR = 27;
volatile unsigned long count = 0;
int lastState = LOW;
unsigned long lastPublish = 0;

void setup() {
  pinMode(PRODUCT_SENSOR, INPUT_PULLUP);
  Serial.begin(115200);
}

void loop() {
  int state = digitalRead(PRODUCT_SENSOR);
  if (state == HIGH && lastState == LOW) {
    count++;
  }
  lastState = state;
  if (millis() - lastPublish >= 1000) {
    lastPublish = millis();
    Serial.print("count=");
    Serial.println(count);
    // Publish count/status here using the MQTT code from Experiment 12.
  }
}
```

### Expected Output
<img width="1231" height="966" alt="Screenshot 2026-12-21 185703" src="https://github.com/user-attachments/assets/bc562eec-29b7-4461-8391-38d168cb9032" />


### Result
A smart machine monitoring prototype with production count, status and fault visualization is demonstrated.

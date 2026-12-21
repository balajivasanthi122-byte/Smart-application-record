## EXPERIMENT 6: Gas sensor monitoring and threshold indication

### Aim
To acquire the analog output of an MQ-series gas sensor and create a threshold-based alarm.

### Learning Objectives
- Read an analog sensor voltage.
- Understand that MQ modules require warm-up and calibration considerations.
- Implement threshold logic.

### Required Components / Software
- Arduino Uno/ESP32
- MQ-2 or MQ-135 module
- LED
- Buzzer

### Theory
MQ-series modules are useful for relative gas/smoke demonstrations. They should not be presented as calibrated laboratory gas analyzers without suitable calibration and controlled test conditions. In the lab, use the analog output to learn thresholding, trend monitoring and alarm handling.

### Connection / Tag Table
| Point | Connection / Tag | Purpose |
| :--- | :--- | :--- |
| AO | Sensor AO -> Arduino A0 or ESP32 ADC capable GPIO | Analog input |
| VCC | Sensor module supply per its specification | Power |
| GND | Sensor GND -> controller GND | Reference |
| Alarm | D8 / GPIO 2 -> LED resistor | Output |
| Buzzer | D9 / GPIO 4 -> buzzer module | Output |

### Procedure
1. Power the module and allow its required warm-up.
2. Read the analog value repeatedly.
3. Select a threshold from observed baseline data; do not assume a universal PPM calibration.
4. Trigger LED/buzzer when the measured value exceeds the threshold.
5. Record clean-air baseline and test values.

### Program / Logic
```cpp
const int GAS_PIN = A0;
const int LED_PIN = 8;
const int BUZZER_PIN = 9;
const int GAS_LIMIT = 450;  // Set from your observed baseline

void setup() {
  pinMode(LED_PIN, OUTPUT);
  pinMode(BUZZER_PIN, OUTPUT);
  Serial.begin(115200);
}

void loop() {
  int value = analogRead(GAS_PIN);
  bool alarm = value >= GAS_LIMIT;
  digitalWrite(LED_PIN, alarm ? HIGH : LOW);
  digitalWrite(BUZZER_PIN, alarm ? HIGH : LOW);
  Serial.print("Gas sensor raw value = ");
  Serial.println(value);
  delay(500);
}
```

### Expected Output
<img width="608" height="706" alt="Screenshot 2026-12-21 181444" src="https://github.com/user-attachments/assets/f06b2350-5046-4709-8bfa-e9bd8d9ffa15" />

### Result
The sensor analog signal is acquired and a threshold alarm is implemented.

## EXPERIMENT 3: ESP32 digital/analog I/O and PWM fundamentals

### Aim
To develop a basic ESP32 application using GPIO, ADC, PWM and serial monitoring.

### Learning Objectives
- Configure ESP32 GPIO as input/output.
- Read an analog voltage with ADC.
- Generate PWM using LEDC/analogWrite according to the installed Arduino-ESP32 core.
- Understand 3.3 V logic and pin restrictions.

### Required Components / Software
- ESP32 DevKit
- LED + 220/330 ohm resistor
- Push button
- 10 kOhm potentiometer
- Breadboard
- USB cable

### Theory
ESP32 GPIOs can be configured as inputs or outputs and the Arduino-ESP32 core provides GPIO, ADC and PWM APIs. Pin availability varies by board, so students should use the exact board pinout. ESP32 logic is 3.3 V; 5 V sensor outputs must not be connected directly to a GPIO unless properly level shifted.

### Connection / Tag Table
| Point | Connection / Tag | Purpose |
| :--- | :--- | :--- |
| LED | GPIO 2 -> resistor -> LED -> GND | Output; use a safe GPIO for the selected board |
| Button | GPIO 4 -> button -> GND | INPUT_PULLUP |
| Potentiometer | Wiper -> GPIO 34 or another ADC capable input on the selected classic ESP32 board | Use a 0–3.3 V range |

### Procedure
1. Select the board in Arduino IDE and verify the serial port.
2. Wire the LED, button and potentiometer.
3. Upload the program.
4. Observe ADC values in Serial Monitor.
5. Press the button to enable/disable PWM brightness.
6. If the selected board differs, change GPIO numbers to match its pinout.

### Program / Logic
```cpp
const int LED_PIN = 2;
const int BUTTON_PIN = 4;
const int ADC_PIN = 34;   // Change to an ADC-capable pin on your board

void setup() {
  pinMode(LED_PIN, OUTPUT);
  pinMode(BUTTON_PIN, INPUT_PULLUP);
  Serial.begin(115200);
}

void loop() {
  int button = digitalRead(BUTTON_PIN);
  int raw = analogRead(ADC_PIN);
  // ESP32 Arduino core supports analogWrite() on supported GPIOs.
  int pwm = map(raw, 0, 4095, 0, 255);
  if (button == LOW) {
    analogWrite(LED_PIN, pwm);
  } else {
    analogWrite(LED_PIN, 0);
  }
  Serial.print("ADC=");
  Serial.print(raw);
  Serial.print(" PWM=");
  Serial.println(button == LOW ? pwm : 0);
  delay(200);
}
```

### Output
<img width="597" height="738" alt="Screenshot 2026-12-21 175229" src="https://github.com/user-attachments/assets/6fb3aadb-5135-4d41-98f5-25a8ad2b9673" />


### Result
The student successfully uses ESP32 GPIO, ADC and PWM in a simple control application.


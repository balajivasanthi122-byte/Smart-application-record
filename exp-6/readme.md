## EXPERIMENT 7: Relay, servo and stepper motor control

### Aim
To control common automation actuators safely using microcontrollers.

### Learning Objectives
- Understand actuator drivers.
- Operate a relay module.
- Control a servo by angle.
- Sequence a stepper motor.

### Required Components / Software
- Arduino/ESP32
- 1-channel relay module
- SG90 servo
- 28BYJ-48 + ULN2003 driver
- Separate motor supply as required

### Theory
Actuators often need more current than a GPIO can provide. Relay modules and motor-driver boards provide the necessary interface. A servo is usually commanded by angle/PWM, while a stepper motor is driven through a dedicated sequence or driver. The experiment emphasizes electrical isolation, common reference and external power where required.

### Connection / Tag Table
| Point | Connection / Tag | Purpose |
| :--- | :--- | :--- |
| Relay IN | D7 / GPIO 16 -> relay IN | Do not drive relay coil directly |
| Servo signal | D9 / GPIO 18 -> servo signal | Use library-supported PWM/timer |
| Stepper IN1-IN4 | D2-D5 -> ULN2003 IN1-IN4 | ULN2003 drives motor coils |
| Motor supply | 28BYJ-48 to driver supply | Separate supply recommended |
| Common | Driver GND and controller reference as required | Follow driver/module wiring |

### Procedure
1. Test the relay using an LED load before any external load.
2. Sweep the servo between 0 and 180 degrees.
3. Rotate the stepper 100 steps clockwise and 100 steps counter-clockwise.
4. Add a push button that starts the sequence.

### Program / Logic
```cpp
// Combined actuator demonstration - Arduino
#include <Servo.h>
#include <Stepper.h>

const int RELAY = 7;
const int BUTTON = 6;
Servo gate;
const int stepsPerRev = 2048;
Stepper motor(stepsPerRev, 2, 4, 3, 5);

void setup() {
  pinMode(RELAY, OUTPUT);
  pinMode(BUTTON, INPUT_PULLUP);
  gate.attach(9);
  gate.write(0);
  motor.setSpeed(10);
}

void loop() {
  if (digitalRead(BUTTON) == LOW) {
    digitalWrite(RELAY, HIGH);   // Check if your relay module is active LOW
    gate.write(90);
    motor.step(256);
    delay(1000);
    motor.step(-256);
    gate.write(0);
    digitalWrite(RELAY, LOW);
    delay(500);
  }
}
```

### Expected Output
<img width="617" height="871" alt="Screenshot 2026-12-21 181947" src="https://github.com/user-attachments/assets/810a358f-fafe-4dac-a37f-a0fe11b10ca4" />


### Result
The relay, servo and stepper motor are controlled using appropriate driver interfaces.

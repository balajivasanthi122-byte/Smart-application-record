## EXPERIMENT 11: UART, I2C and SPI communication practical

### Aim
To demonstrate three common embedded communication buses and identify where each is useful in automation and IoT.

### Learning Objectives
- Transmit a serial message using UART.
- Read a shared sensor/display using I2C.
- Exchange bytes using SPI.
- Compare wiring, addressing and speed characteristics qualitatively.

### Required Components / Software
- Arduino/ESP32
- I2C LCD or I2C sensor
- SPI device such as microSD module or SPI display (or two-board SPI demo)
- USB-UART or second board
- Jumper wires

### Theory
UART is a point-to-point asynchronous serial interface with TX/RX. I2C is a two-wire addressed bus commonly used for sensors and displays. SPI uses clock and separate data/control lines and is often chosen for higher-throughput local peripherals. Exact voltage levels and supported pins depend on the selected board.

### Connection / Tag Table
| Point | Connection / Tag | Purpose |
| :--- | :--- | :--- |
| UART | TX -> RX, RX -> TX, common GND | Cross-over between two endpoints |
| I2C | SDA and SCL -> corresponding device pins | Use pull-ups provided by module or added as appropriate |
| SPI | SCK, MOSI, MISO, CS -> device pins | CS selects the intended device |

### Procedure
1. Part A UART: open Serial Monitor and send a command.
2. Part B I2C: scan the bus and identify a connected device address.
3. Part C SPI: use a simple device/library test or two-board loopback where supported.
4. Record the number of wires, addressing method and typical use case.

### Program / Logic

#### A) UART echo test
```cpp
void setup() {
  Serial.begin(115200);
}

void loop() {
  if (Serial.available()) {
    String s = Serial.readStringUntil('\n');
    Serial.print("RX: ");
    Serial.println(s);
  }
}
```

#### B) I2C scanner (Arduino-compatible boards)
```cpp
#include <Wire.h>

void setup() {
  Wire.begin();
  Serial.begin(115200);
  for (byte a = 1; a < 127; a++) {
    Wire.beginTransmission(a);
    if (Wire.endTransmission() == 0) {
      Serial.print("I2C device at 0x");
      Serial.println(a, HEX);
    }
  }
}

void loop() {}
```

#### C) SPI starter
```cpp
#include <SPI.h>

void setup() {
  Serial.begin(115200);
  SPI.begin();
}

void loop() {
  digitalWrite(SS, LOW);
  SPI.beginTransaction(SPISettings(1000000, MSBFIRST, SPI_MODE0));
  byte rx = SPI.transfer(0x55);
  SPI.endTransaction();
  digitalWrite(SS, HIGH);
  Serial.println(rx, HEX);
  delay(1000);
}
```

## EXPERIMENT 11: UART, I2C and SPI communication practical

### Aim
To demonstrate three common embedded communication buses and identify where each is useful in automation and IoT.

### Learning Objectives
- Transmit a serial message using UART.
- Read a shared sensor/display using I2C.
- Exchange bytes using SPI.
- Compare wiring, addressing and speed characteristics qualitatively.

### Required Components / Software
- Arduino/ESP32
- I2C LCD or I2C sensor
- SPI device such as microSD module or SPI display (or two-board SPI demo)
- USB-UART or second board
- Jumper wires

### Theory
UART is a point-to-point asynchronous serial interface with TX/RX. I2C is a two-wire addressed bus commonly used for sensors and displays. SPI uses clock and separate data/control lines and is often chosen for higher-throughput local peripherals. Exact voltage levels and supported pins depend on the selected board.

### Connection / Tag Table
| Point | Connection / Tag | Purpose |
| :--- | :--- | :--- |
| UART | TX -> RX, RX -> TX, common GND | Cross-over between two endpoints |
| I2C | SDA and SCL -> corresponding device pins | Use pull-ups provided by module or added as appropriate |
| SPI | SCK, MOSI, MISO, CS -> device pins | CS selects the intended device |

### Procedure
1. Part A UART: open Serial Monitor and send a command.
2. Part B I2C: scan the bus and identify a connected device address.
3. Part C SPI: use a simple device/library test or two-board loopback where supported.
4. Record the number of wires, addressing method and typical use case.

### Program / Logic

#### A) UART echo test
```cpp
void setup() {
  Serial.begin(115200);
}

void loop() {
  if (Serial.available()) {
    String s = Serial.readStringUntil('\n');
    Serial.print("RX: ");
    Serial.println(s);
  }
}
```

#### B) I2C scanner (Arduino-compatible boards)
```cpp
#include <Wire.h>

void setup() {
  Wire.begin();
  Serial.begin(115200);
  for (byte a = 1; a < 127; a++) {
    Wire.beginTransmission(a);
    if (Wire.endTransmission() == 0) {
      Serial.print("I2C device at 0x");
      Serial.println(a, HEX);
    }
  }
}

void loop() {}
```

#### C) SPI starter
```cpp
#include <SPI.h>

void setup() {
  Serial.begin(115200);
  SPI.begin();
}

void loop() {
  digitalWrite(SS, LOW);
  SPI.beginTransaction(SPISettings(1000000, MSBFIRST, SPI_MODE0));
  byte rx = SPI.transfer(0x55);
  SPI.endTransaction();
  digitalWrite(SS, HIGH);
  Serial.println(rx, HEX);
  delay(1000);
}
```
### Expected Output
<img width="618" height="868" alt="Screenshot 2026-12-21 182930" src="https://github.com/user-attachments/assets/b447602c-31f7-40c0-9e37-cbb30d949f50" />


### Result
The student demonstrates and compares UART, I2C and SPI communication.



<!-- Scroll to page 53 for Expected Output, Result, Viva Questions, Troubleshooting, and Extension Activity -->

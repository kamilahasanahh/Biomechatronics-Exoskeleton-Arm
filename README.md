# Exoskeleton Arm

An Arduino-based wearable prototype designed to monitor and detect abnormal hand tremors using the MPU6050 IMU sensor. When acceleration exceeds a predefined threshold, the system triggers a localized alarm via a buzzer and displays a warning message on an SSD1306 OLED screen.

## 🛠️ Components Used

* **Microcontroller:** ESP32 or Arduino (Code configured for ESP32/Arduino with Pin 18).
* **Sensor:** MPU6050 (3-Axis Accelerometer & Gyroscope).
* **Display:** SSD1306 OLED (128x64 resolution via I2C).
* **Output:** Active/Passive Buzzer for audio alerts.

---

## 🌟 Key Features

* **Real-time Monitoring:** Continuously tracks movement across X, Y, and Z axes.
* **Tremor Detection Logic:** Uses an adjustable threshold to identify significant vibrations.
* **Dual Alert System:**
  * **Visual:** Displays "Tremor Detected!" on the OLED screen.
  * **Audible:** Plays a programmed melody sequence when a tremor is detected.
* **Live Data Stream:** Prints raw accelerometer data to the Serial Monitor and the OLED display for debugging and analysis.

### 🔧 AutoCAD Diagram of Exoskeleton Arm

<div align="center">
  <br>
  <img width="1631" height="1111" alt="3d ss" src="https://github.com/user-attachments/assets/cdd3a03c-5547-4ee6-9531-30391197eb63" />
  <br>
</div>

### 🔧 Tinkercad Diagram of Exoskeleton Arm Circuit Components

<div align="center">
  <br>
  <img width="688" height="558" alt="rangkaian" src="https://github.com/user-attachments/assets/e6b1983c-5d50-46fb-904a-dc012db1d535" />
  <br>
</div>

---

## 📐 Circuit Connection (I2C)

| Component | Pin (MPU6050/OLED) | Microcontroller Pin |
| --- | --- | --- |
| **VCC** | Power | 3.3V / 5V |
| **GND** | Ground | GND |
| **SCL** | I2C Clock | SCL (GPIO 22 on ESP32) |
| **SDA** | I2C Data | SDA (GPIO 21 on ESP32) |
| **Buzzer** | Positive (+) | GPIO 18 |

---

## 🚀 Getting Started

### **Libraries Required**

You must install the following libraries via the Arduino Library Manager:

1. `Adafruit MPU6050`
2. `Adafruit SSD1306`
3. `Adafruit Unified Sensor`

### **Installation**

1. Connect your hardware according to the pinout table above.
2. Open the `.ino` file in the Arduino IDE.
3. Select your board (e.g., ESP32 Dev Module).
4. Click **Upload**.
5. Open the **Serial Monitor** at **115200 baud** to see the live data.

---

## ⚙️ Configuration

You can customize the sensitivity of the device by modifying the following line in the code:

```cpp
#define TREMOR_THRESHOLD 15.0 // Lower this value for higher sensitivity

```

Increasing this value means the device will only trigger for very violent movements, while lowering it will make it sensitive to slight shakes.

---

## 📜 Project Structure

* `setup()`: Initializes Serial communication, I2C sensor, and OLED display.
* `loop()`: Constantly polls the MPU6050 for acceleration events.
* `tone()`: Generates the frequency for the buzzer alert.
* `display.display()`: Refreshes the OLED screen with new data.

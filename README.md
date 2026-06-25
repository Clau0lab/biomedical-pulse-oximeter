# biomedical-pulse-oximeter
A beginner-friendly Arduino pulse oximeter project
# 🫀 Low-Cost IoT Pulse Oximeter & Heart Rate Monitor

A beginner-friendly biomedical and electrical engineering project that measures heart rate and blood oxygen levels (SpO2) using an Arduino and the MAX30102 sensor.

## 🚀 Features
* Real-time heart rate (BPM) tracking.
* Blood oxygen saturation (SpO2) percentage calculation.
* Live serial plotting of the photoplethysmogram (PPG) wave.

## 🛠️ Hardware Requirements
* **Microcontroller:** Arduino Uno / Nano / ESP32
* **Biomedical Sensor:** MAX30102 Pulse Oximeter Module
* **Display:** 16x2 I2C LCD Screen
* **Miscellaneous:** Breadboard, Jumper wires

## 🔌 Circuit Diagram & Wiring

| MAX30102 Pin | Arduino Pin | Description |
| ------------ | ----------- | ----------- |
| VCC          | 3.3V        | Power       |
| GND          | GND         | Ground      |
| SDA          | A4          | I2C Data    |
| SCL          | A5          | I2C Clock   |

*(Tip: Add a screenshot of your wiring diagram from Fritzing or Tinkercad here!)*

## 📦 Software Libraries Used
* `Wire.h` (Built-in I2C library)
* `MAX30105.h` (SparkFun MAX3010x library)
* `LiquidCrystal_I2C.h`

## 📖 How to Run This Project
1. Clone this repository: `git clone https://github.com`
2. Open `/code/pulse_oximeter.ino` in the Arduino IDE.
3. Install the required libraries via the Arduino Library Manager.
4. Connect your hardware, select your board/port, and click **Upload**.
5. Open the Serial Plotter at **115200 baud** to see your pulse waveform.

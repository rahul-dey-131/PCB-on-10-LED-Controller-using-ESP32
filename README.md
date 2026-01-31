 
# 💡 ESP32 10-LED Controller Board

Building on the earlier **5V DC Regulated Power Supply**, this project steps into active control with the **ESP32 10-LED Controller Board**. Instead of just supplying power, this design uses a powerful microcontroller to intelligently drive a colorful LED array, making it ideal for experiments, indicators, and interactive lighting projects.

---

## 🚀 Overview

At the core of this board is the **ESP32 DevKit V1**, offering ample processing power along with built-in **Wi-Fi and Bluetooth** for future IoT extensions. An **LM2596 buck converter** efficiently handles voltage regulation, allowing the board to accept a wide range of input voltages without excessive heat dissipation.

The PCB features **10 individually controlled LEDs**, grouped by color, making it suitable for LED sequencing, PWM dimming, or visual status indication.

---

## ✨ Key Features

* **Efficient Power Regulation**
  An **LM2596 buck converter module** steps down the input voltage to safely power the ESP32 via its VIN pin.

* **10-Channel LED Output**
  Includes **10 through-hole LEDs**:

  * Red × 3
  * Green × 4
  * Blue × 3

* **Manual User Input**
  Two onboard tactile push buttons (**KEY1 & KEY2**) allow mode switching, pattern control, or user interaction.

* **Reliable Current Limiting**
  Each LED is paired with a dedicated resistor to ensure consistent brightness and long-term reliability.

---

## 🛠️ How It Works

1. **Power Input (P1)**
   A DC supply is connected via a 2-pin screw terminal.

2. **Voltage Regulation (U1)**
   The **LM2596 buck converter** steps the input voltage down to a level suitable for the ESP32.

3. **Control Unit (ESP32)**
   The ESP32 drives each LED using its GPIO pins, enabling patterns, animations, and brightness control.

4. **LED Output Stage**
   All LEDs share a common ground rail, while individual GPIO control allows independent operation.

---

## 📋 Bill of Materials (BOM)

| Component             | Description                                 | Quantity |
| --------------------- | ------------------------------------------- | -------- |
| **MCU**               | ESP32 DevKit V1 (30-Pin)                    | 1        |
| **Voltage Regulator** | LM2596 Buck Converter Module                | 1        |
| **Red LEDs**          | 3mm Through-Hole                            | 3        |
| **Green LEDs**        | 3mm Through-Hole                            | 4        |
| **Blue LEDs**         | 3mm Through-Hole                            | 3        |
| **Resistors**         | 0805 or Through-Hole (LED current limiting) | 10       |
| **Push Buttons**      | K2-3.6 × 6.1 SMD Tactile Switch             | 2        |

---

## 📂 Project Structure

```
├── Schematics/   → EasyEDA source files and PDF schematics
├── Hardware/     → Gerber files and drill data for PCB fabrication
└── Firmware/     → Example Arduino / MicroPython LED control code
```

---

## 📌 Applications

* LED sequencing and chasing effects
* PWM brightness control experiments
* Visual status or notification systems
* ESP32 GPIO learning and demos
* IoT-enabled lighting projects

---

## ✍️ Author

Designed by **Rahul**
**PDE Workshop**
**Revision:** 1.0

---
 

# Temperature Controlled Motor (ATmega)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

A simple embedded system that turns a DC motor **ON** when the temperature reaches **35°C** and turns it **OFF** when the temperature drops below that threshold.  
Designed for **ATmega** (e.g., ATmega32/16/328P) using **Microchip Studio** and simulated in **Proteus**.

---

## 📌 Features

- Reads temperature from an analog sensor (LM35 / thermistor).
- Compares reading with a **35°C threshold**.
- Drives a DC motor via a transistor or relay.
- Real‑time simulation in Proteus.

---

## 🧰 Components

| Component          | Description                         |
|--------------------|-------------------------------------|
| ATmega (any model) | e.g., ATmega32, ATmega16, ATmega328P |
| Temperature sensor | LM35 (0–100°C, 10mV/°C)            |
| DC motor           | 5V–12V                              |
| Resistors          | 1kΩ, 10kΩ (if needed)               |
| Power supply       | 5V / 12V                            |

---

## ⚙️ How It Works

1. The **ADC** of the ATmega reads the analog voltage from the LM35.
2. The voltage is converted to temperature (°C):  
   `Temp (°C) = (ADC_value * Vref) / (1024 * 0.01)`  
   (0.01 because LM35 gives 10mV per °C)
3. If `Temp >= 35°C` → set a digital pin **HIGH** → motor turns ON.
4. If `Temp < 35°C` → set the pin **LOW** → motor turns OFF.
5. A small **hysteresis** (optional) can be added to prevent rapid toggling.

---

## 📁 Repository Structure
temperature-control-motor/
├── README.md
├── firmware/
│   ├── src/
│   │   └── main.c
│   ├── temperature_control.atsln
│   └── temperature_control.cproj
├── hardware/
│   └── temperature_control.pdsprj      # Proteus schematic + simulation
├── output/
│   └── temperature_control.hex
└── docs/
└── schematic.png                

---

## 🛠️ Setup & Simulation (Proteus)

### 1. Open the Proteus design
- Double‑click `hardware/temperature_control.pdsprj` (or open it from Proteus).

### 2. Load the firmware
- Right‑click the ATmega → **Edit Properties**.
- In **Program File**, browse to `output/temperature_control.hex`.
- Set the **Clock Frequency** to 8 MHz (or match your Microchip Studio project).

### 3. Simulate
- Click the **Play** button (bottom left).
- Adjust the LM35 temperature by changing its **value** (right‑click → **Edit Properties** → enter e.g., 0.35 V for 35°C).
- Watch the motor spin when the voltage reaches 0.35 V (35°C).

> **Note**: If you don’t have a real LM35 model, you can use a **potentiometer** to simulate the sensor voltage:  
> 0.35 V → 35°C, 0.20 V → 20°C, etc.

---

## 💻 Microchip Studio Setup

1. Open the solution file `firmware/temperature_control.atsln`.
2. Build the project (F7) → generates the `.hex` file in the `output/` folder.
3. Edit `main.c` to change the threshold or pin assignment.

### Code snippet (core logic)

```c
#define THRESHOLD_TEMP 35  // degrees Celsius
#define MOTOR_PIN       PD0

int main(void) {
    ADC_init();
    DDRD |= (1 << MOTOR_PIN);
    
    while(1) {
        float temperature = read_temperature();
        
        if(temperature >= THRESHOLD_TEMP) {
            PORTD |= (1 << MOTOR_PIN);   // Motor ON
        } else {
            PORTD &= ~(1 << MOTOR_PIN);  // Motor OFF
        }
        _delay_ms(500);
    }
}

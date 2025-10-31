---

# ⚡ **Hardware Architecture**
This section details the physical and electronic design of the Smart Sumo Robot.

---

## 🧱 Components
* Arduino IDE
* Arduino Uno Microcontroller
* Adafruit 1.0 L293D Motor Driver
* TCRT5000 3-Channel Line Sensor
* 2 3.7V 18650 Li-ion Batteries
* 2-Cell Battery Holder
* 2 N20 500RPM or 1000RPM 6V Geared DC Motor with Wheels
* 2 N20 Motor Bracket
* Caster Wheel
* Laser Cut Acrylic
* 3M Nuts, Bolts, Spacers

---

## 🔋 System Diagram
```
BAT 2S (7.4V) ── Main Switch ── Fuse ──+--------------------+
                                      |                    |
                                      +─> L293D MOTOR VIN  |─> DC Motors (left/right)
                                      |                    |
                                      +─> 5V BUCK (if L293D needs 5V logic)
                                      |         |
                                      |         +─> 5V ──> Arduino UNO (5V pin or Vin via regulator)
                                      |                 └─> TCRT5000 (Vcc = 5V)
                                      |
                                     GND (common)
Signal: Arduino digital PWM/DIR pins ──> L293D inputs
Sensors -> Arduino analog/digital pins
```

---

## ⚙️ Power Flow
- Battery: 2 × 18650 in series → nominal 7.4 V. Suitable to supply L293D motor VIN and a buck converter input.
- Motor supply: Battery → Fuse → L293D motor VIN → L293D outputs → DC motors. Put a bulk electrolytic (470 µF–1000 µF) across motor VIN to absorb spikes.
- Logic / MCU: Use a 5V buck regulator (or the Uno’s onboard regulator if you feed Vin with ~7–12V). Recommended: battery → buck (5V, ≥2 A) → Arduino 5V rail. TCRT5000 sensors run at 5V.
- Grounds: Connect GND of battery, L293D, buck regulator, Arduino and sensors.
- Safety: Battery protection circuit/PCM in holder. Add an inline fuse sized ~2–5 A depending on motor stall current. Add TVS diode or diodes across motor driver outputs if not present.

---

## ⚠️ Notes
- Always power off the robot before rewiring.  
- Use a dedicated switch for safe operation.  
- Keep sensor cables short to reduce noise interference.
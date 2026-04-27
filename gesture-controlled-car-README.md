# 🤚 Gesture Controlled Car — MPU6050 + RF 433MHz

A wireless gesture-controlled RC car where you tilt your hand to drive. An MPU6050 strapped to a glove reads tilt angles and sends direction commands over 433MHz RF to a receiver on the car — no Bluetooth, no WiFi, just raw RF.

---

## 📋 Table of Contents

- [Demo](#-demo)
- [How It Works](#-how-it-works)
- [System Overview](#-system-overview)
- [Hardware Required](#-hardware-required)
- [Circuit Connections](#-circuit-connections)
- [Libraries](#-libraries)
- [Gesture Map](#-gesture-map)
- [How to Upload](#-how-to-upload)
- [Tuning & Troubleshooting](#-tuning--troubleshooting)
- [Project Structure](#-project-structure)
- [License](#-license)

---

## 🎥 Demo

https://github.com/user-attachments/assets/Video

---

## 📸 Photos

| Transmitter (Glove) | Receiver (Car) |
|---|---|
| ![Transmitter glove](Image1) | ![Receiver car](Image2) |

---

## ⚙️ How It Works

```
 ┌──────────────────────┐          ┌──────────────────────┐
 │   TRANSMITTER SIDE   │          │    RECEIVER SIDE     │
 │                      │   RF     │                      │
 │  MPU6050             │ 433MHz   │  FS1000A → XY-MK-5V  │
 │  reads tilt angle    │ ──────►  │  decodes command     │
 │                      │          │                      │
 │  Maps angle to cmd:  │          │  Drives 2 motors via │
 │  F / B / L / R / S  │          │  L293D IC            │
 │                      │          │                      │
 │  Arduino Uno         │          │  Arduino Uno         │
 └──────────────────────┘          └──────────────────────┘
```

The MPU6050's pitch (forward/backward tilt) and roll (left/right tilt) axes are read and mapped to one of five commands. The command character is transmitted over 433MHz using the **RadioHead ASK** library. The receiver decodes it and drives the two motors for differential steering.

---

## 🗺️ System Overview

| Side | Role | Key Components |
|---|---|---|
| Transmitter | Worn on hand | Arduino Uno, MPU6050, FS1000A TX |
| Receiver | Mounted on car | Arduino Uno, XY-MK-5V RX, L293D, 2× DC motors |

---

## 🛒 Hardware Required

### Transmitter Side

| Component | Qty | Notes |
|---|---|---|
| Arduino Uno | 1 | |
| MPU6050 IMU module | 1 | I2C |
| FS1000A 433MHz TX module | 1 | Bare transmitter |
| 9V battery + clip | 1 | Powers Uno |
| Jumper wires | — | |

### Receiver Side (Car)

| Component | Qty | Notes |
|---|---|---|
| Arduino Uno | 1 | |
| XY-MK-5V 433MHz RX module | 1 | Bare receiver |
| L293D IC (DIP-16) | 1 | ⚠️ see warning below |
| DC gear motors | 2 | Differential drive |
| Wheels + chassis | 1 set | |
| 5V–6V battery | 1 | 4× AA recommended — see L293D warning |
| Jumper wires | — | |

> ⚠️ **L293D Warning:** The L293D has a ~2.8V internal voltage drop, so motors receive less voltage than the supply. It is also limited to 600mA per channel. It works fine for small DC gear motors drawing under 400mA, but for any future build switch to a **TB6612FNG** (no voltage drop, 1.2A per channel) or **L298N module** (2A per channel). Do not use a 9V battery on VCC2 — motors will only see ~6.2V and may overheat the IC.

---

## 🔌 Circuit Connections

### Transmitter — Arduino Uno

```
                   ┌──────────────┐
  MPU6050 SDA ─────┤ A4           │
  MPU6050 SCL ─────┤ A5           │
  MPU6050 VCC ─────┤ 5V           │
  MPU6050 GND ─────┤ GND          │
                   │              │
  FS1000A DATA ────┤ D12    UNO   │
  FS1000A VCC ─────┤ 5V           │
  FS1000A GND ─────┤ GND          │
                   └──────────────┘
```

> 💡 Solder a 17cm wire to the FS1000A ANT pad for noticeably better range (quarter-wavelength antenna at 433MHz = 17.3cm).

### Receiver — Arduino Uno

```
                   ┌──────────────┐
  XY-MK-5V DATA ───┤ D11    UNO   │
  XY-MK-5V VCC ────┤ 5V           │
  XY-MK-5V GND ────┤ GND          │
                   │              │
  L293D IN1 ───────┤ D4           │  Left  motor direction A
  L293D IN2 ───────┤ D5  (PWM)   │  Left  motor direction B
  L293D IN3 ───────┤ D6  (PWM)   │  Right motor direction A
  L293D IN4 ───────┤ D7           │  Right motor direction B
                   │              │
  Common GND ───── ┤ GND          │
                   └──────────────┘
```

### L293D Wiring (DIP-16)

```
          ┌────────────────┐
  EN1,2 ──┤ 1           16 ├── VCC1 → 5V (Uno)
  IN1   ──┤ 2           15 ├── IN4  → D7
  OUT1  ──┤ 3           14 ├── OUT4 → Right Motor −
  GND   ──┤ 4           13 ├── GND
  GND   ──┤ 5           12 ├── GND
  OUT2  ──┤ 6           11 ├── OUT3 → Right Motor +
  IN2   ──┤ 7           10 ├── IN3  → D6
  VCC2  ──┤ 8            9 ├── EN3,4 → 5V
          └────────────────┘
   ↑ Battery + (5–6V)

  Pin 1  (EN1,2)  → 5V          Always enabled
  Pin 2  (IN1)    → D4          Left motor direction A
  Pin 3  (OUT1)   → Left Motor +
  Pin 6  (OUT2)   → Left Motor −
  Pin 7  (IN2)    → D5 (PWM)   Left motor direction B
  Pin 8  (VCC2)   → Battery +  Motor supply (5–6V)
  Pin 9  (EN3,4)  → 5V          Always enabled
  Pin 10 (IN3)    → D6 (PWM)   Right motor direction A
  Pin 11 (OUT3)   → Right Motor +
  Pin 14 (OUT4)   → Right Motor −
  Pin 15 (IN4)    → D7          Right motor direction B
  Pin 16 (VCC1)   → 5V (Uno)   Logic supply
  Pins 4,5,12,13  → GND        Connect ALL four — used as heatsink path
```

> ⚠️ **Connect all 4 GND pins.** Missing even one increases heat buildup and can cause thermal shutdown mid-run.

---

## 📦 Libraries

Install via **Sketch → Include Library → Manage Libraries**:

| Library | Install name | Used for |
|---|---|---|
| RadioHead | `RadioHead` by Mike McCauley | 433MHz RF send/receive |
| Wire | Built-in | MPU6050 I2C |

> ⚠️ Use **RadioHead**, not the older VirtualWire — VirtualWire is unmaintained and conflicts with other libraries. RadioHead's `RH_ASK` driver works on the same FS1000A + XY-MK-5V hardware.

---

## 🤚 Gesture Map

MPU6050 mounted on the back of the hand, chip face up, X-axis pointing toward fingers.

| Hand Position | Axis | Threshold | Command | Car Action |
|---|---|---|---|---|
| Flat / level | both axes | < ±15° | `S` | **Stop** |
| Tilt forward | Pitch | > +15° | `F` | **Forward** |
| Tilt backward | Pitch | < −15° | `B` | **Backward** |
| Tilt left | Roll | < −15° | `L` | **Turn Left** (left motor reverse) |
| Tilt right | Roll | > +15° | `R` | **Turn Right** (right motor reverse) |

The 15° deadzone around level prevents command jitter when the hand is nearly flat. Adjust `THRESHOLD` in the transmitter code to taste.

---

## 💻 How to Upload

**Step 1 — Upload Receiver first (car stays still, no battery yet):**
1. Connect car Arduino via USB
2. Open `receiver/receiver.ino`
3. Tools → Board → Arduino Uno, select correct COM port
4. Upload

**Step 2 — Upload Transmitter:**
1. Connect glove Arduino via USB
2. Open `transmitter/transmitter.ino`
3. Upload

**Step 3 — Power both independently:**
- Car: battery → L293D VCC2; L293D 5V out → Arduino Vin
- Glove: 9V battery → Arduino barrel jack or Vin

**Step 4 — Verify:**
- Open Serial Monitor on transmitter (115200 baud)
- Tilt the glove and confirm commands print: `Sending: F`
- Car should respond to each tilt

---

## 🔧 Tuning & Troubleshooting

**Car doesn't move at all**
- Check all 4 L293D GND pins (4, 5, 12, 13) are connected to ground
- Verify EN1,2 (pin 1) and EN3,4 (pin 9) are tied to 5V
- Open Serial Monitor on receiver to check commands are arriving

**RF signal drops / short range**
- Solder a 17cm wire antenna to the FS1000A ANT pad
- Keep TX and RX antennas parallel and vertical
- Move away from WiFi routers — 433MHz can be disrupted by 2.4GHz interference

**Car goes the wrong direction**
- Swap the two wires on that motor's OUT pins on L293D (e.g. swap OUT1 ↔ OUT2)

**Gestures feel too sensitive or laggy**
- Change `#define THRESHOLD 15` in transmitter code — higher = less sensitive

**MPU6050 reads 0 or NaN**
- Confirm SDA→A4, SCL→A5
- Default I2C address is `0x68`. If AD0 pin is pulled HIGH, change to `0x69` in code

**One motor spins, other doesn't**
- Each motor needs its own EN pin tied HIGH — check pins 1 and 9 on the L293D
- Also check all four GND pins are connected

---

## 📁 Project Structure

```
gesture-controlled-car/
├── transmitter/
│   └── transmitter.ino     ← Upload to glove Arduino
├── receiver/
│   └── receiver.ino        ← Upload to car Arduino
├── Image1                  ← Transmitter glove photo
├── Image2                  ← Receiver car photo
├── Video                   ← Demo video
├── README.md
└── LICENSE
```

---

## 🗺️ Upgrade Ideas

- [ ] Add speed control — map tilt angle magnitude to PWM value
- [ ] Upgrade RF to NRF24L01 (2.4GHz) for longer range and two-way feedback
- [ ] Replace L293D with TB6612FNG for better efficiency and no voltage drop
- [ ] Add OLED on glove showing live command and tilt angle
- [ ] Add a buzzer on car that beeps when signal is lost

---

## 📄 License

MIT License — free to use, modify, and distribute with attribution.

---

## 🙋 Author

**Fawaz**
SR University, Telangana | Centre for Creative Cognition

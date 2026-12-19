# person-following autonomous robot

a 4WD robot that detects a person and follows them at a set distance — built from the ground up in C++ on Arduino, with a Raspberry Pi vision layer planned.

**Status:** In progress — proportional distance control working; three-sensor ultrasonic array wired and reading; heading control and a 3D-printed sensor/camera bracket next.


<!-- Add demo video link here -->

---

## Approach

Instead of building "person following" all at once, the project is broken into small, measurable sub-goals. Each piece is built, then **tested and characterized** before the next layer goes on top:

1. Motor control with variable speed (PWM) ✅
2. Characterize motors and sensor ✅
3. Non-blocking distance control ✅
4. Drive-straight trim + proportional control ✅
5. Three-sensor ultrasonic array (center = distance, angled sides = heading) ⏳
6. Differential-drive kinematics (smooth turning) + heading control
7. Camera-based steering (color first, then person detection)

---

## Hardware

| Component | Role |
|---|---|
| OSOYOO FlexiRover 4WD chassis | Frame, 4 geared DC motors |
| Arduino Uno | Real-time motor control + sensing (C++) |
| L298N H-bridge motor driver | Drives motors from battery power, controlled by Arduino PWM |
| 3× HC-SR04 ultrasonic sensors | Center: distance to target · Left/right (angled outward): heading |
| Half-size breadboard | Shared 5V / GND rails for the sensors (temporary, until a custom shield) |
| 2× 18650 Li-ion cells | Motor power |
| Raspberry Pi 4 + Arducam OV5647 | Vision layer (planned) |

### Wiring (current build)

**Motors.** Each side's two motors share one driver channel. In code:

```cpp
Robot myRobot(9, 11, 12, 6, 8, 7);  // (leftEN, leftDir1, leftDir2, rightEN, rightDir1, rightDir2)
```

| Signal | Driver pin | Arduino pin |
|---|---|---|
| Left side speed (PWM) | ENA | D9 |
| Left side direction | IN1 / IN2 | D12 / D11 |
| Right side speed (PWM) | ENB | D6 |
| Right side direction | IN3 / IN4 | D7 / D8 |
| Driver ground | GND | GND (shared with Uno) |

*`forward()` drives `dir1` HIGH and `dir2` LOW, so the direction pins are listed in the order that makes each side drive forward.*

**Ultrasonic sensors.** Pinged one at a time to avoid crosstalk.

| Sensor | TRIG | ECHO |
|---|---|---|
| Center | D4 | D3 |
| Left (angled out) | A1 | A2 |
| Right (angled out) | D13 | A3 |
| All VCC / GND | Breadboard 5V rail / GND rail (fed from Uno 5V / GND) | |

*Right TRIG is on D13 (an output) on purpose: the Uno's onboard LED on D13 can interfere with an input, so ECHO stays off that pin.*

**Reserved pins** (kept free for planned upgrades):

| Pin(s) | Saved for |
|---|---|
| A0 | Battery-voltage monitor (voltage divider) |
| A4 / A5 | I2C — IMU |
| D2 | Wheel encoder (interrupt pin) |
| D0 / D1 | Serial link to the Raspberry Pi |
| D5 / D10 | Spare PWM |

> **Servo note:** the Arduino Servo library takes over PWM on D9 and D10. The left-side speed pin (ENA) is on D9, so adding a servo would mean moving it.

### Maintenance log

- **Dec 2026 — travel damage repair.** One motor shaft snapped, one wheel broke, and the ENA control wire's pin broke off.
  - Front-right motor remounted **flipped** to use its second (intact) output shaft. Flipping a motor reverses its direction relative to the robot, and both motors on a side share one driver channel, so its two wires were swapped by **re-pinning its connector**.
  - Broken wheel replaced (new wheel 64.9 mm vs. original 65.6 mm, a ~1% difference — far smaller than the motor-to-motor variation the trim already handles).
  - ENA wire spliced to a new male pin with a WAGO 221 inline lever connector.
  - After reassembly the motor plugs ended up on the opposite driver channels, so the `Robot` constructor was updated to the mapping above. Confirmed with `testLeftOnly()` and `motorTest()` (all four wheels forward).

## Software

Object-oriented C++, one class per part:

- **`Motor`** — stores its 3 pins; `forward(speed)`, `backward(speed)`, `stop()`. Direction set by the two IN pins (H-bridge), speed set by PWM on the enable pin.
- **`Sensor`** — HC-SR04 driver. `readCM()` fires a 10 µs trigger pulse, times the echo with `pulseIn()`, and converts to distance: $d = \frac{t \times 0.0343}{2}$, then applies a calibration factor. `readAverage()` averages multiple readings.
- **`Robot`** — owns a left and right `Motor` (built via initializer list) and coordinates both sides, including a per-side trim so the robot drives straight.

The main loop is **non-blocking** (`millis()`-based) with two independent timers:
- **30 ms** — read **one** sensor in round-robin order **C → L → C → R** (center updates every ~60 ms, sides every ~120 ms), then update the motors
- **100 ms** — log readings over serial; a `PLOT_MODE` switch picks Serial Plotter format (`L:..,C:..,R:..,Target:..`) or fixed-width columns for the Serial Monitor

### Current controller: proportional distance control

$$e = d - d_{\text{target}}, \qquad \text{speed} = \text{constrain}(K_p \cdot |e|,\ 120,\ 255)$$

| Setting | Value | Why |
|---|---|---|
| Target distance | 37 cm | Comfortable following distance |
| Dead band | ±3 cm | Stop when close enough instead of hunting |
| $K_p$ | 7 | Picked by testing 3, 5, 7, 8 (3 too soft, 8 too aggressive) |
| Speed floor | 120 | Motor deadzone: the slower side needs ~100 PWM to start, plus trim |

The sign of $e$ picks the direction: positive (too far) → forward, negative (too close) → backward. No echo → stop.

---

## Test Results

Full write-ups: [motor thresholds](docs/tests/motor-pwm-min.md) · [sensor accuracy](docs/tests/sensor-accuracy.md) · [zone overshoot](docs/tests/zone-overshoot.md)

### 1. Motor PWM start thresholds


Ramped PWM from 0 upward in steps of 10 and recorded where each side began turning.

| Side | PWM to start moving |
|---|---|
| Left | 80 |
| Right | 100 |

*Note: these were originally recorded with the sides swapped. A wheels-in-air test (below) revealed the code's motor channels were mapped to the wrong sides.* *Measured before the December 2026 motor repair; worth re-measuring.*

### 2. Ultrasonic sensor accuracy and calibration

Flat wall/door target, sensor level, 10-sample averages at each distance.

**Before calibration:**

| Actual (cm) | Measured (cm) | Error (cm) | Error (%) | Spread |
|---|---|---|---|---|
| 10.2 | 9.33 | −0.87 | 8.5% | ±0.02 |
| 20.3 | 19.52 | −0.78 | 3.8% | ±0.02 |
| 30.5 | 29.85 | −0.65 | 2.1% | ±0.03 |
| 50.8 | 49.4 | −1.4 | 2.8% | ±0.2 |
| 71.1 | 68.3 | −2.8 | 3.9% | ±0.07 |
| 101.6 | 98.60 | −3.0 | 3.0% | ±0.03 |
| 152.4 | 148.53 | −3.9 | 2.5% | ±0.03 |

The sensor was highly repeatable but consistently read ~3% short, a systematic bias rather than random noise. I added a calibration factor in `readCM()`:

```cpp
const float CAL_FACTOR = 1.03;  // wall test: sensor read ~3% short
```

**After calibration:**

| Actual (cm) | Before (cm) | After (cm) | Error before | Error after |
|---|---|---|---|---|
| 30.5 | 29.85 | 30.78 | −2.1% | +0.9% |
| 50.8 | 49.4 | 50.50 | −2.8% | −0.6% |
| 101.6 | 98.60 | 101.44 | −3.0% | −0.2% |
| 152.4 | 148.53 | 151.16 | −2.5% | −0.8% |

### 3. Zone controller stopping overshoot

Target at ~80 cm; robot drives in at PWM 150 and stops when it crosses 40 cm. Overshoot = 40 − final distance.

| Trial | Start (cm) | Stopped at (cm) | Overshoot (cm) |
|---|---|---|---|
| 1 | 78.8 | 33.79 | 6.2 |
| 2 | 79.5 | 35.09 | 4.9 |
| 3 | 79.8 | 32.20 | 7.8 |
| 4 | 80.0 | 33.51 | 6.5 |
| 5 | 79.6 | 34.04 | 6.0 |

**Average overshoot: 6.3 ± 1.0 cm** at an approach speed of **~40 cm/s**.

**Takeaways:**
- The robot coasts ~6 cm after the motors cut — momentum the on/off zone controller doesn't account for.
- Run-to-run variation comes from the 60 ms sample rate: at 40 cm/s the robot travels up to 2.4 cm between readings.
- Estimated deceleration from the data: $a = \frac{v^2}{2d} \approx 1.2\ \text{m/s}^2$.
- **This is the baseline** for proportional control, which should slow the robot *before* the target instead of stopping abruptly.

### 4. Proportional control vs. zone control

Same setup as test 3, now with the proportional controller ($K_p = 7$). Both controllers trigger their stop at 40 cm, so the coast distances compare directly.

| Trial | Stopped at (cm) | Coast past 40 cm | Distance from 37 cm target |
|---|---|---|---|
| 1 | 35.35 | 4.65 | 1.65 |
| 2 | 36.95 | 3.05 | 0.05 |
| 3 | 36.41 | 3.59 | 0.59 |
| 4 | 36.42 | 3.58 | 0.58 |
| 5 | 34.52 | 5.48 | 2.48 |

| | Zone controller | Proportional controller |
|---|---|---|
| Coast past stop point | 6.3 ± 1.0 cm | **4.1 ± 1.0 cm** (~35% less) |
| Settling error from target | — | **1.1 ± 1.0 cm** |

**Takeaways:**
- Slowing down on approach cut the coast by about a third.
- The remaining coast comes from the 120 PWM speed floor (motor deadzone): near the target the robot can't go slower than that. Next steps: active braking and a derivative (damping) term.
- Analyzed in MATLAB. *Measured before the December 2026 motor repair.*

---

## Roadmap

- [x] Per-side trim so the robot drives straight
- [x] Proportional distance control ($\text{speed} = K_p \cdot (d - d_{\text{target}})$) — re-ran overshoot test and compared
- [x] Apply sensor calibration factor and re-test accuracy
- [x] Wire a three-sensor ultrasonic array with round-robin pinging
- [ ] Beam-width test → choose side-sensor mounting angle so the sensor cones overlap without gaps
- [ ] 3D-printed sensor bracket (with camera ledge and cable slots), designed in Fusion
- [ ] Heading control from the side sensors: $\omega = K_\theta (d_R - d_L)$
- [ ] Differential-drive kinematics: command forward speed $v$ and turn rate $\omega$, convert to wheel speeds
- [ ] Active braking and a derivative term on distance control
- [ ] Custom Arduino shield (KiCad) with locking sensor connectors and battery-voltage monitoring
- [ ] Raspberry Pi + camera: follow a colored target, then a person (MediaPipe)
- [ ] Pi ↔ Arduino serial link, then ROS2 node architecture

---

## Author

**Vince Watson Jr.** — Electrical Engineering, Florida State University

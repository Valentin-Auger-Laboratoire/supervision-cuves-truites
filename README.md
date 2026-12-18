# Trout tank monitoring (Arduino + Processing)

**▶ Web demo:** https://valentin-auger-laboratoire.github.io/portfolio/demos/cuves-truites/
4 tanks simulated over 24 h: my 2023 program replayed (with the photo's screen reproduced) next to a corrected version.

![Monitoring dashboard during a test](images/05-ecran-interface-test.jpg)

## Context
Final-year project in **STI2D, digital systems (SIN) option** (French technology high-school track, December 2022 – March 2023), on fish farming. Trout need water of constant quality:
- an ideal temperature between **12 and 17 °C**; they suffer from **20 °C** and die around **24 °C**;
- clear water;
- tanks that are always full.

The system designed here **automatically monitors the tanks of a fish farm**:
- it measures the **temperature**, **turbidity** and **fill level** of each tank;
- it plans a **solenoid valve** to refill a tank when the level drops below 80 %;
- it shows everything on a **Processing dashboard** monitoring the 4 tanks.

## Architecture

![Wiring diagram](images/00-schema-cablage.svg)

| Function | Component | Role |
|---|---|---|
| Process | Arduino Uno + Grove shield | Reads the sensors and sends a serial frame |
| Measure temperature | Grove temperature sensor (100 kΩ NTC thermistor) | Water temperature, in °C |
| Measure water quality | Analog turbidity sensor | Turbidity, in NTU |
| Measure level | Grove ultrasonic ranger | Distance to the surface, converted to a fill level |
| Refill | Relay + solenoid valve | Open the water inlet |
| Monitor | PC + Processing | Display of the 4 tanks |

Pin details, formulas and the exact behaviour of the code are in [`docs/brochage.md`](docs/brochage.md).

## Flowcharts

| Arduino | Processing |
|---|---|
| ![Arduino flowchart](images/02-algorigramme-arduino.png) | ![Processing flowchart](images/03-algorigramme-processing.png) |

## Arduino program: [`code/arduino/supervision_cuve`](code/arduino/supervision_cuve)
On each loop iteration, the program:
1. computes the **temperature** from the thermistor (B-parameter law, B = 4275);
2. computes the **fill level** from the distance measured by the ultrasonic sensor;
3. computes the **turbidity** from the sensor voltage (manufacturer's calibration polynomial);
4. sends the frame `temperature,fill,turbidity` over the serial port, at 9600 baud.

The original `.ino` file was not kept. This program is a **faithful transcription of the screenshots in my 2023 slides**. On review, no line prevented compilation, so I did not change anything.

## Processing dashboard: [`code/processing`](code/processing)
- **`maquette_4_cuves`**: the first static mock-up of the screen, with 4 tanks, fixed values and tank 4 in red to show an alert.

  ![4-tank mock-up](images/04-maquette-4-cuves.png)

- **`interface_bassin`**: the connected dashboard. I **started from an AranaCorp interface example** ("Simple Interface", ControlP5 library) and adapted it:
  - removed the sample widgets (button, list, checkbox, text field);
  - **serial port reading** and splitting of the frame into 3 values;
  - drawing of the title, the frame and the **4 tanks**;
  - live display of the **3 measurements of tank 1**.

  For publication, I renamed the window title (it was still called "AranaCorp - Simple Interface"). I also replaced a downloaded picture with a drawing of the tanks made in code, at the same place and size.

## Test
The sensors were wired and tested on the bench, and the dashboard was run with the Arduino connected (photo at the top of the page; the downloaded picture is blurred in it).

| Turbidity sensor | Grove shield and ultrasonic sensor |
|---|---|
| ![Turbidity sensor](images/06-capteur-turbidite.jpg) | ![Shield and ultrasonic sensor](images/07-shield-ultrason.jpg) |

---

## Review in 2026
Going back over the project, I re-read the code and the screen photo the way you review a system before commissioning it. Here is what this review brings out and what I would do for a version 2.

1. **Fill level: relate the measurement to the real tank.** The formula `(2000 − d)·100/2000` amounts to assuming a 20 m deep tank: for a real tank, it always gives a result close to 100 %. It should start from the distances measured with the tank "empty" (d_empty) and "full" (d_full): `fill = (d_empty − d) / (d_empty − d_full) × 100`, clamped between 0 and 100 %.
2. **Solenoid valve: code the flowchart's rule.** Pin D2 is set up, but the flowchart's "level < 80 % → open" rule is not yet in the program. To keep the valve from chattering around the threshold, it needs hysteresis: open below 80 %, close above 90 %. The valve state should also be sent back in the frame, to display it.
3. **Alerts: move from the mock-up to the connected dashboard.** The mock-up shows the alert in red, but the connected dashboard has no thresholds yet. For trout, the obvious thresholds are **20 °C** (stress) and **24 °C** (danger), abnormal turbidity and a level that is too low. Each tank should turn orange or red based on these thresholds.
4. **Serial reading: diagnosing the screen photo.** In the test photo, tank 1 shows *Temperature 100*, *Turbidity 0* and *Fill 1783*. These numbers are in the wrong places:
   - 100 % is exactly what the fill formula gives when the ultrasonic sensor gets no echo (d = 0);
   - 1783.44 corresponds **exactly** to `analogRead(A1) = 311`, i.e. 1.52 V, through the turbidity formula (310 would give 1771.99 and 312 would give 1794.84). The sensor was therefore **outside its valid range** (2.5 to 4.2 V).

   A frame arrived **without its first field** (the temperature): `100.00,1783.44`. Processing put 100 into "Temperature" and 1783.44 into "Fill". It then threw an exception when reading `values[2]`, which did not exist, so "Turbidity" stayed at its initial value, 0. These three causes together give exactly the screen in the photo. Two points in the code make this kind of problem likely. On the Arduino side, the loop has no `delay` and floods the serial port. On the Processing side, the code reads `values[1]` and `values[2]` after only checking `values.length > 0`. For a version 2: a tagged frame (`T=…;R=…;N=…`), a field-count check, one reading per second, and port selection in the dashboard rather than `Serial.list()[2]`.
5. **Turbidity: respect the formula's domain.** The calibration polynomial is only valid between about 2.5 and 4.2 V. Outside this range, it gives negative values (−4,353 NTU at 0 V). The voltage should be clamped, "out of range" flagged, and the sensor calibrated with clear water.
6. **Hardware: adapt the sensors to water, then multiply by 4.** The Grove temperature module is not waterproof: for measurements in water, a waterproof probe such as the DS18B20 is better suited. Today, only tank 1 is equipped. For 4 tanks, 4 sensor sets are needed: a shared 1-Wire bus for the temperature probes, analog inputs or a multiplexer for turbidity, and 4 rangers.

## What the project taught me
- starting from a biological need (trout thresholds) to define the quantities to measure;
- making a microcontroller and a PC dashboard talk over a **serial link**;
- **reusing an existing example and crediting it**, then adapting it to my needs;
- and, looking back: **a displayed value that makes no sense is a clue** to follow (here, about the serial frame format).

## Repository layout
```
code/arduino/supervision_cuve/   final Arduino program (transcribed from the 2023 screenshots)
code/processing/interface_bassin/ connected dashboard (adapted from an AranaCorp example)
code/processing/maquette_4_cuves/ static mock-up of the 4 tanks
docs/brochage.md                  pins, serial frame, formulas, exact behaviour, thresholds
images/                           wiring diagram (SVG), flowcharts, mock-up, photos
```
Software: Arduino IDE (Seeed Grove "Ultrasonic Ranger" library) and Processing 3 (Serial library, included).

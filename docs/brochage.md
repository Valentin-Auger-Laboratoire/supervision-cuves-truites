# Pin mapping and exact behaviour

Sources:
- `code/arduino/supervision_cuve/supervision_cuve.ino` (March 2023, transcribed from the screenshots, unchanged);
- `code/processing/interface_bassin/interface_bassin.pde` (February 2023).

## Pin mapping (tank 1, the only one wired)

| Arduino pin | Component | Role | In the code |
|---|---|---|---|
| A0 | Grove temperature sensor (100 kΩ NTC thermistor, B = 4275) | Water temperature | `pinTempSensor = A0` |
| D4 | Grove ultrasonic ranger (SIG, single wire) | Distance from sensor to water surface | `Ultrasonic ultrasonic(4)` |
| A1 | Analog turbidity sensor (0 to 5 V output) | Water turbidity | `analogRead(A1)` |
| D2 | Solenoid valve, through a relay | Tank refilling | `Electrovanne = 2`, set as output but **never driven** |
| USB | PC (Processing) | Serial link at 9600 baud | `Serial.begin(9600)` |

## Exact behaviour of the Arduino program

| Item | Value |
|---|---|
| Loop period | **no `delay`**: the loop runs as fast as possible. Serial sending (≈ 20 characters at 9600 baud, i.e. ≈ 20 ms) and the ultrasonic measurement set the pace, so about **25 to 40 ms per frame**. Without an echo, the ultrasonic wait can reach the library's maximum `pulseIn` timeout |
| Frame sent | `temperature,fill,turbidity\r\n`, each number with **2 decimals** (`Serial.print(float)`). Example: `18.42,99.60,1.95\r\n` |
| Order of values | 1. temperature (°C), 2. fill level (%), 3. turbidity (NTU) |
| Temperature | `R = R0·(1023/a − 1)`, then `T = 1 / (ln(R/R0)/B + 1/298.15) − 273.15`. If `a = 0` (sensor unplugged) or `a = 1023`, the formula gives −273.15 °C |
| Fill level | `(2000 − d)·100 / 2000`, with d in cm. 2000 cm = 20 m: for d = 10 cm, the result is 99.5 % |
| No ultrasonic echo | `MeasureInCentimeters()` returns **0**, so the fill level is **100.00 %** |
| Turbidity | `V = analogRead(A1)·5/1024`, then `NTU = −1120.4·V² + 5742.3·V − 4352.9`. Formula valid for about 2.5 V ≤ V ≤ 4.2 V: at 5 V it gives −3,651; at 0 V, −4,352.9; about 1,800 both around 3.6 V and around 1.52 V (the parabola takes that value twice) |
| Solenoid valve | pin D2 as output, **never set HIGH or LOW**: the flowchart's "level < 80 % → open" rule is not coded |

## Reading on the Processing side (`interface_bassin.pde`)

| Step | Code | Note |
|---|---|---|
| Port | `new Serial(this, Serial.list()[2], 9600)` | 3rd port in the list, hard-coded |
| Splitting | `bufferUntil('\n')`, then `readStringUntil('\n')`, `trim()`, `split(…, ',')` and `float()` | — |
| Assignment | `if (values.length > 0) { v1 = values[0]; v2 = values[1]; v3 = values[2]; }` | Does not check that there are 3 values. An incomplete frame causes an error or shifts the values |
| Display (tank 1) | `v1` → "Temperature", `v2` → "Fill level", `v3` → "Turbidity" (3 decimals) | Tanks 2 to 4: labels only |
| Alerts | none in the connected dashboard (tanks always green) | The static mock-up shows tank 4 in red |

### Screen photo during a test (`images/05-ecran-interface-test.jpg`)
Values shown for tank 1: **Temperature 100.000**, **Turbidity 0.000**, **Fill 1783.440**. Exact explanation:
- 100 = **fill level** with a zero ultrasonic echo (d = 0 → 100.00 %);
- 1783.44 = **turbidity** for exactly `analogRead(A1) = 311` (V = 1.5186 V, outside the 2.5 to 4.2 V range; 310 → 1771.99 and 312 → 1794.84);
- the frame arrived **without its first field**: `100.00,1783.44`. This gives `v1 = 100` and `v2 = 1783.44`, then `values[2]` throws an exception (ArrayIndexOutOfBounds), so `v3` stays at 0.

The web demo reproduces this screen identically.

## Requirement thresholds (for a corrected version)

| Quantity | Threshold |
|---|---|
| Ideal temperature | 12 to 17 °C |
| Stress | ≥ 20 °C |
| Mortality | ≈ 24 °C |
| Very cold water tolerated | down to 3 °C |
| Fill level | open the solenoid valve below 80 % |

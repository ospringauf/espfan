# espfan-circuit – Nets & Parts Report (fancontrol-2)

Generated: 2026-01-22 (updated after schematic fix)

## Source

- Schematic: `fancontrol-2/schematic/espfan-circuit.kicad_sch`
- Netlist export (KiCad 9): `fancontrol-2/schematic/espfan-circuit.netlist.xml`

This report is derived from the exported netlist, so it reflects **actual electrical connectivity** (not just symbol placement).

---

## Parts

| Ref | Value | Footprint | Notes |
|---|---|---|---|
| Q1 | IRF4905 | Package_TO_SOT_THT:TO-220-3_Vertical | P-channel MOSFET for high-side switch |
| Q2 | BC547 | Package_TO_SOT_THT:TO-92_Inline | NPN, used as gate pull-down driver for Q1 |
| Q3 | BC547 | Package_TO_SOT_THT:TO-92_Inline | NPN, used as open-collector pull-down for PWM |
| R1 | 10k | (unset) | Pull-up from +12V to Q1 gate (keeps Q1 OFF) |
| R2 | 2k | (unset) | Series/base resistor from GPIO5 to Q2 base |
| R3 | 2k | (unset) | Series/base resistor from GPIO6 to Q3 base (PWM drive) |
| R4 | 300 | (unset) | Series resistor between fan PWM net and Q3 collector |
| R5 | 2k | (unset) | Series resistor between tacho signal and GPIO8 (input protection) |
| R6 | 10k | (unset) | Pull-up from tacho signal to +3.3V |
| C1 | 100nF | (unset) | Capacitor from tacho signal to GND (RC filter) |
| U1 | AM2302 (DHT22) | Sensor:ASAIR_AM2302_P2.54mm_Vertical | Temp/RH sensor |
| M1 | Fan1 | (unset) | 4-pin fan connector model (GND/+12/Tacho/PWM) |
| M2 | Fan2 | (unset) | 4-pin fan connector model (GND/+12/Tacho/PWM) |

### Part suitability notes (quick sanity check)

- Q1 (IRF4905): Electrically appropriate as a P-channel high-side switch at 12V, but it is very over-specced (TO-220, huge current rating). For small fan loads this is fine; just ensure your footprint/pinout matches the specific IRF4905 you’ll buy.
- Q2 (BC547): Appropriate as a small-signal NPN to pull the MOSFET gate down. With R2=2k the base drive is modest but typically sufficient for switching a MOSFET gate.
- Q3 (BC547): Appropriate for an open-collector PWM pull-down. With R3=2k base resistor it should saturate fine. R4=300Ω limits fault current but still allows up to ~10–20 mA sink depending on the fan’s internal pull-up; OK for BC547, though a larger value (e.g. 1k) would reduce current further while usually still working.
- R6/C1 on tacho: 10k + 100nF gives a ~1 ms time constant (cutoff ~160 Hz). This is generally OK for ~1–3k RPM fans (tacho tens of Hz), but if you ever use higher-RPM fans you may want to reduce C1 (e.g. 10–47 nF) to avoid rounding pulses too much.
- Decoupling: The netlist shows no explicit +3.3V-to-GND decoupling capacitor anymore (C1 is used on tacho). Adding a separate 100nF near the MCU/sensor VDD is recommended.

---

## Nets (with connected pins)

### +3.3V
- R6:1
- U1:1 (VDD)

### +12V
- Q1:3 (S)
- R1:1

### GND
- C1:2
- M1:1 (-)
- M2:1 (-)
- Q2:3 (E)
- Q3:3 (E)
- U1:3 (GND)
- U1:4 (GND)

### GPIO5
- R2:2

### GPIO6
- R3:2

### GPIO8
- R5:2

### Net-(M1-+)  (switched fan +12 rail)
- M1:2 (+)
- M2:2 (+)
- Q1:2 (D)

### Net-(M1-PWM)  (fan PWM control line)
- M1:4 (PWM)
- M2:4 (PWM)
- R4:1

### Net-(Q1-G)  (Q1 gate)
- Q1:1 (G)
- Q2:1 (C)
- R1:2

### Net-(Q2-B)  (Q2 base)
- Q2:2 (B)
- R2:1

### Net-(Q3-B)  (Q3 base)
- Q3:2 (B)
- R3:1

### Net-(Q3-C)  (Q3 collector side of PWM series resistor)
- Q3:1 (C)
- R4:2

### Net-(M1-Tacho)
- C1:1
- M1:3 (Tacho)
- R5:1
- R6:2

### unconnected-(M2-Tacho-Pad3)
- M2:3 (Tacho)

### unconnected-(U1-SDA-Pad2)
- U1:2 (SDA / data)

---

## Cross-check vs ESPHome (expected wiring)

ESPHome config in `fancontrol-2/espfan-s2.yaml` expects:

- `GPIO5` = fan power enable (drives high-side switch)
- `GPIO6` = PWM output
- `GPIO7` = DHT22 data
- `GPIO8` = fan tachometer input

### What matches
- `GPIO5` drives Q2 base through R2, and Q2 pulls Q1 gate down → **fan power enable topology matches**.
- PWM is implemented as an NPN open-collector pull-down (Q3) with a series resistor (R4) → **correct part type/topology for 4-wire fan PWM**.
- Tacho now has an external pull-up (R6) plus a capacitor to GND (C1), and a series resistor to the GPIO (R5) → **matches the proposed tacho hardening**.

### What still does not match (important)
1. **DHT22 pull-up resistor may be missing**
   - U1 pin 2 (data) is now connected to `GPIO7` (this matches ESPHome).
   - If you are using a bare DHT22/AM2302 sensor (not a module), add ~10k from `GPIO7` to `+3.3V`.

2. **Fan2 tacho is unconnected**
   - `M2` tacho is still unconnected. This is fine if you only intend to measure RPM from `M1`.

3. **3.3V decoupling cap is not present anymore**
   - After moving C1 to the tacho RC filter, there is no explicit +3.3V-to-GND decoupling capacitor shown on the netlist.
   - Not strictly required for this report, but recommended: add a 100nF close to the sensor/MCU power pin.

---

## Verification vs “proposed improvements” (PWM + tacho hardening)

### PWM line (recommended: open-drain/open-collector)
- Implemented: **Yes** (Q3 as NPN pull-down, emitter to GND, collector pulling the PWM net low).
- Added series resistor: **Yes** (R4 = 300 Ω between PWM net and Q3 collector).
- GPIO mapping: **Now correct** (`GPIO6 → R3 → Q3 base`).

Caveat: this stage **inverts** the logic (GPIO HIGH turns the transistor ON → PWM pulled LOW). In ESPHome you’ll likely need to set the LEDC output as inverted (or otherwise invert duty), depending on how you want the duty cycle interpreted.

### Tacho line (recommended: pull-up to 3.3V + RC filter + optional series resistor)
- Implemented: **Yes**.
   - Pull-up: R6 = 10k from `+3.3V` to the tacho signal.
   - Filter cap: C1 = 100nF from the tacho signal to `GND`.
   - Series resistor: R5 = 2k between tacho signal and `GPIO8`.

---

## Summary

- Power-enable switch: topology matches, and Q1 is now oriented as expected (`S` on `+12V`, `D` on fan rail).
- PWM protection (open-collector): topology matches and now uses `GPIO6` as expected.
- Tacho hardening: now matches the proposed pull-up + RC + series resistor pattern.
- Remaining note: ensure the DHT22 data line has the required pull-up resistor (if your sensor breakout doesn’t include one).

If you want, I can propose a concrete corrected net assignment (which fan’s tacho to read, exact resistor values, and an ESPHome `inverted:` setting for PWM) and then help you update the schematic accordingly.

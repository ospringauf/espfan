# ESP Fan Controller

ESPHome-based fan controller for 12V PWM fans integrated with Home Assistant.

## Hardware

### Components Used

- **Microcontroller**: LOLIN/Wemos ESP32-S2 Mini
- ~~**Fans**: 2x Thermalright TL-C14CW (14cm, 4-pin PWM, max 0.13A each)~~
- **Fans**: 3x Arctic P14 Slim PWM PST (120-1800 rpm, 0.19A, 12V, 4-pin)
- **Temperature Sensor**: DHT22 (temperature and humidity)
- **Buck Converter**: MP2315 (12V → 5V, 3A, ~95% efficiency)
- **MOSFET**: IRF4905 (P-channel, high-side switch, TO-220)
- **Transistors**:
   - BC547 (NPN, MOSFET gate driver)
   - BC547 (NPN, PWM open-collector pull-down)
- **Resistors / Capacitor (per schematic)**:
   - 10kΩ (MOSFET gate pull-up to +12V)
   - 2kΩ (GPIO5 → Q2 base)
   - 2kΩ (GPIO6 → Q3 base)
   - 300Ω (series on PWM line)
   - 2kΩ (series on tacho into GPIO8)
   - 10kΩ (tacho pull-up to +3.3V)
   - 100nF (tacho RC filter to GND)
- **Power Supply**: 12V 2-4A (sufficient for two fans + ESP32)
- **WiFi**: Uses the board's built-in antenna

### TODO

All previous TODOs around PWM/tacho protection are implemented in the current schematic:

- PWM is driven via an NPN open-collector stage with a series resistor.
- Tacho has an external pull-up, RC filter to GND, and a series resistor into the ESP32 pin.

Remaining optional improvements:

- Add an explicit 100nF decoupling capacitor between +3.3V and GND near the ESP32-S2 module/sensor.
- If your DHT22/AM2302 is a bare sensor (not a module), ensure there is a 10k pull-up on the data line.

### Why High-Side Switching?

The P-channel MOSFET high-side switch is **essential** for this design. Testing showed that with a low-side (N-channel) switch, the fans would leak enough current through the PWM and Tacho signal lines to keep spinning even when disconnected from ground. The high-side switch completely cuts +12V power to the fans, ensuring true off state.

## Pin Assignment (ESP32-S2 Mini)

This file documents the ESP32-S2 variant (see `fancontrol-2/espfan-s2.yaml`). Pin choices use a contiguous GPIO block (5-8) for easier routing on one PCB edge and to avoid typical ESP32 boot/strapping pins.

| GPIO Pin | Function | Connection | Notes |
|----------|----------|------------|-------|
| GPIO5 | Power Enable | BC547 base via 2kΩ resistor | Avoids GPIO0 boot/strapping behaviour |
| GPIO6 | PWM Output | Fan PWM via NPN open-collector stage | 25 kHz PWM signal; inverted in ESPHome |
| GPIO7 | DHT22 Data | DHT22 sensor data pin | If using a DHT22 module, pull-up is typically built in; if using a bare sensor, add 10kΩ pull-up to 3.3V |
| GPIO8 | Tachometer | Fan tacho wire (one fan) | External pull-up + RC filter + series resistor |
| 5V (USB/VBUS) | Power | MP2315 OUT+ → board USB 5V/VBUS | Board generates 3.3V internally |
| GND | Common ground | Fans GND, ESP32‑S2 GND, MP2315 GND, DHT22 GND | Common ground is critical |

![ESP32-S2-mini pinout](esp32s2mini_pinout.png)
## Wiring

### Circuit Diagram

![schematic](schematic.png)
#### Power Switching Circuit (High-Side P-Channel MOSFET)

```
+12V Power Supply
    |
   +----------------+--- IRF4905 Source (pin 3)
    |                |
    |              10kΩ
    |                |
   |                +--- IRF4905 Gate (pin 1)
    |                          |
    |                     BC547 Collector (pin 1)
    |
   +------ IRF4905 Drain (pin 2) --- Both Fans +12V (switched)
    
ESP32-S2 GPIO5 --- 2kΩ --- BC547 Base (pin 2)

ESP32-S2 GND --- BC547 Emitter (pin 3)
             |
             +--- Power Supply GND --- Both Fans GND
```

**How the power switch works:**
1. GPIO5 HIGH → BC547 conducts → Gate pulled to GND → P-channel MOSFET ON → Fans powered
2. GPIO5 LOW → BC547 off → Gate pulled to +12V via 10kΩ → P-channel MOSFET OFF → Fans unpowered
3. The BC547 transistor provides level shifting and isolation between ESP32 (3.3V) and 12V rail

### DHT22 Sensor

- **VCC** (Pin 1) → ESP32-S2 3.3V
- **Data** (Pin 2) → GPIO7
- **GND** (Pin 4) → ESP32-S2 GND
- Add a 10kΩ pull-up resistor between VCC and Data (or use DHT22 module with built-in resistor)

### Fan Connections (4-pin PWM fan)

Each fan has 4 wires:
1. **Black** - Ground (GND) → Power supply GND (common ground with ESP32)
2. **Yellow** - +12V → IRF4905 Drain (pin 2) - switched power
3. **Green** - Tachometer signal → GPIO8
4. **Blue** - PWM control → PWM open-collector stage (driven by GPIO6)

### Power Supply

The system is powered from a single 12V power supply:

```
12V Power Supply (2-4A recommended)
   ├─[+12V]─→ IRF4905 Source → Fans (switched)
    ├─[+12V]─→ MP2315 Buck Converter IN+
    └─[GND]──→ MP2315 GND, BC547 Emitter, Fans GND, ESP32-S2 GND, DHT22 GND
                    ↓
              MP2315 Buck Converter (12V → 5V)
                    ↓
        [5V OUT]─→ ESP32-S2 Mini USB 5V/VBUS (USB connector/cable or VBUS pad)
        [GND]────→ ESP32-S2 GND
```

**Important Power Notes:**
- **Use MP2315 buck converter** for high efficiency and low heat dissipation
- Set buck converter output to exactly **5.0V** before connecting the ESP32-S2 board (verify with multimeter)
- Feed the board via **USB 5V/VBUS** (the board regulates to 3.3V internally)
- **Common ground is critical** - connect all GND points together
- ESP32-S2 power consumption:  ~80-150mA typical, peaks to ~350mA during WiFi
- Avoid back-powering paths (don't power via 3V3 while also plugging in USB unless you know the board supports it)
- Total system power depends mostly on your fan count/current

**MP2315 Buck Converter Setup:**
1. Connect 12V input to MP2315 IN+ and GND
2. Adjust output potentiometer to exactly 5.0V (measure with multimeter at OUT+ and GND)
3. Disconnect 12V input
4. Connect 5V output to ESP32-S2 Mini USB 5V/VBUS (USB connector/cable or VBUS pad)
5. Reconnect 12V input and verify voltage is still 5.0V

**Power Supply Sizing:**
- Fan current depends on your model; example: Arctic P14 Slim PWM PST is 0.19A each.
- ESP32-S2: ~0.15A average
- Recommended: 12V 2A power supply minimum
- MP2315 can handle up to 3A output at 5V

### Circuit Notes

- The tachometer signals are open-collector outputs that pull to ground
- The tacho input uses an external pull-up, RC filter, and a series resistor (see TODO section above)
- PWM frequency is set to 25kHz (standard for 4-pin PWM fans)
- Both fans share the same PWM signal, so they run at the same speed
- PWM is driven through an inverting open-collector stage; ESPHome is configured with `inverted: true`
- The 10kΩ pullup resistor keeps the MOSFET OFF during ESP32 boot/reset
- Avoid using GPIO0 as a control signal in this design
- Most 4-wire PC fans use 2 pulses per revolution → `rpm_multiplier: "0.5"`


## Home Assistant Integration

Once flashed and connected, the following entities will be available:

### Sensors
- **Temperature**: Current temperature reading from DHT22 sensor
- **Humidity**: Current humidity reading from DHT22 sensor
- **Fan RPM**: Real-time RPM sensor via GPIO8 tacho

### Controls
- **Fan**: On/Off switch and speed control (0-100%) - used in Manual mode
- **Auto Mode**: Switch to toggle between Auto and Manual mode

### Operating Modes

**Manual Mode** (Auto Mode switch OFF):
- Full manual control via Home Assistant
- Use the Fan entity to control on/off and speed (0-100%)

**Auto Mode** (Auto Mode switch ON):
- Fan speed automatically controlled by temperature
- Temperature-based control curve:
   - ≤34°C: Fan off (0%)
   - 34°C - 60°C: Linear increase (0% to 100%)
   - ≥60°C: Full speed (100%)
        Includes 2°C hysteresis to prevent rapid on/off cycling:
          - When the fan is already running, the "turn-off" threshold is lowered to `temp_min - temp_hysteresis`.
               - Example with defaults: `temp_min=34°C`, `temp_hysteresis=2°C` → fan turns on above 34°C, but will only turn off when temperature falls below 32°C.
- Manual fan controls are overridden

## Configuration

All configurations can be adjusted via the `substitutions` section in `fancontrol-2/espfan-s2.yaml`:

```yaml
substitutions:
   temp_min: "34.0"          # Temperature where fan starts (°C)
   temp_max: "60.0"          # Temperature where fan reaches 100% (°C)
  temp_hysteresis: "2.0"    # Prevents rapid on/off cycling (°C)
  rpm_multiplier: "0.5"     # RPM calculation factor (0.5 for 2 pulses/rev)
  fan_min_power: "0.20"     # Minimum PWM duty (20% - prevents buzzing)
   update_interval: "60s"    # Sensor polling interval
```

### RPM Multiplier

The `rpm_multiplier` depends on your fan's tachometer signal:
- **2 pulses per revolution**: Use `0.5` (most common)
- **1 pulse per revolution**: Use `1.0`
- **4 pulses per revolution**: Use `0.25`

To find your fan's pulse rate:
1. Set `rpm_multiplier: "1.0"`
2. Note the RPM reading in Home Assistant
3. Compare with the fan's rated RPM (usually printed on the fan)
4. Adjust multiplier: `correct_multiplier = rated_rpm / measured_rpm`

## Setup

1. **Hardware Assembly**:
   - Build the power switching circuit (see Wiring section above)
   - Connect MP2315 buck converter and set to 5.0V
   - Wire DHT22 sensor, fans, and tacho signals

2. **Software Configuration**:
   - Edit `secrets.yaml` with your WiFi credentials and passwords
   - (Optional) Adjust temperature thresholds in `espfan.yaml` substitutions

3. **Flash ESP32-S2** using ESPHome:
   ```bash
   esphome run espfan-s2.yaml
   ```
   - First flash requires USB connection
   - Subsequent updates can use OTA (Over-The-Air)

4. **Add to Home Assistant**:
   - Device should be auto-discovered via API integration
   - If not, manually add ESPHome integration with device IP


## Troubleshooting

### WiFi connectivity issues
- Check WiFi signal strength in ESPHome logs
- Ensure router supports 2.4 GHz (ESP32-S2 doesn't support 5 GHz)
- Try reducing distance to WiFi router during initial setup

### Fans don't turn off completely
- Verify 10kΩ pullup resistor is connected between MOSFET gate and +12V
- Check BC547 transistor wiring (Collector to Gate, Emitter to GND)
- Measure gate voltage when GPIO5 is LOW (should be ~12V)

### Fans briefly turn on during boot
- With the default mapping (GPIO5), this usually should not happen. If it does, check that GPIO5 is not floating and that the 10k pullup to +12V is present.

### Fan RPM reads incorrectly
- Adjust `rpm_multiplier` substitution (see Configuration section)
- Most fans use 2 pulses/revolution, so multiplier is often 0.5
- Verify tacho wire connected to GPIO8
- Verify the external pull-up / RC / series resistor network is present (if using the schematic)

### DHT22 not responding
- Verify 10kΩ pull-up resistor is present between VCC and Data
- Check sensor power supply (3.3V)
- Verify Data is on GPIO7
- Try different DHT22 module (some are defective)

### Fan doesn't turn off in auto mode
- Check that temperature is below `temp_min - temp_hysteresis`
- Example: With defaults (temp_min=30°C, hysteresis=2°C), fan turns off below 28°C
- Verify Auto Mode switch is ON in Home Assistant
- Check ESPHome logs for temperature control decisions

### ESP32-S2 won't flash or boot
- Ensure MP2315 output is exactly 5.0V (measure with multimeter)
- Check USB cable supports data (not just power)
- Hold BOOT button while connecting USB to enter bootloader mode
- Verify common ground between power supply and ESP32-S2

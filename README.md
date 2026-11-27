# SenseBin: IoT-Based Solar-Powered Smart Dustbin

Real-time waste level and gas/odour monitoring with a solar-powered NodeMCU (ESP8266), Firebase Realtime Database and a web dashboard.

> Research project presented at **IC-ECBE 2026** (26-27 Mar 2026), hosted by K.S.R. College of Engineering (Autonomous), Tamil Nadu, and INTI International University, Malaysia.

![SenseBin dashboard](images/dashboard.png)
<!-- Add: images/dashboard.png (dashboard screenshot) -->

## Overview

Traditional waste collection relies on manual inspection and fixed schedules. This leads to overflowing bins, unpleasant odours, and collection trips to bins that are only partly full.

SenseBin monitors a dustbin continuously and sends its status to the cloud, so waste collectors can see which bins actually need attention.

## Features

- **Fill-level monitoring** with an HC-SR04 ultrasonic sensor, converted to a percentage (empty / partially filled / full)
- **Air-quality and odour monitoring** with an MQ-135 gas sensor (Fresh / Moderate / Unhealthy / Toxic)
- **Cloud storage** of fill level, air quality, timestamp and alert status in Firebase Realtime Database
- **Web dashboard** (HTML, CSS, JavaScript) with live values, history charts and colour-coded status
- **Alert flags** set automatically in the database when fill level or gas level crosses a threshold
- **Solar-powered operation** with a lithium-ion battery, charging module and MT3608 boost converter
- **Low-power design** using deep-sleep between readings
- **Reliability measures**: reading averaging, data validation, automatic Wi-Fi reconnection, NTP-synchronised timestamps

## Hardware

| Component | Purpose |
|---|---|
| NodeMCU (ESP8266) | Main controller with built-in Wi-Fi |
| HC-SR04 ultrasonic sensor | Measures distance to the waste surface |
| MQ-135 gas sensor | Detects air-quality changes (NH₃, CO₂, CH₄ sensitivity) |
| Solar panel | Charges the battery during the day |
| Rechargeable lithium-ion battery | Stores energy |
| Charging module + MT3608 booster | Stable supply for the controller and sensors |
| Protection diode | Prevents reverse current |
| Voltage divider (10 kΩ / 20 kΩ) | Steps the ultrasonic Echo signal from 5 V to 3.3 V |
| SIM800 / SIM808 GSM module (optional) | Designed for future long-range connectivity |

## System Architecture

```
Solar panel -> Charging module + MT3608 booster -> NodeMCU (ESP8266)
                                                     ^   ^
                     HC-SR04 ultrasonic sensor ------+   +------ MQ-135 gas sensor

NodeMCU --Wi-Fi--> Firebase Realtime Database --> Web Dashboard
```

![System architecture](images/architecture.png)
<!-- Add: images/architecture.png (Figure 1 from the paper) -->

## How It Works

1. On power-up the NodeMCU initialises the sensors and connects to Wi-Fi.
2. The ultrasonic sensor measures the distance to the waste; the MQ-135 reads an analog gas value.
3. Multiple readings are averaged and validated to remove noise.
4. Values are converted to a fill percentage and an air-quality category.
5. A data packet (fill level, air quality, timestamp) is sent to Firebase. Alert status is updated if a threshold is exceeded.
6. The dashboard reads from Firebase and displays live and historical data.
7. The controller enters deep sleep, then wakes up to repeat the cycle.

### Fill level

```
Fill Level (%) = (1 - Distance / Bin Height) x 100
```

The prototype uses a 40 cm bin height. When the measured distance equals the bin height the bin is 0% full.

### Air quality (MQ-135 analog value)

| Analog value | Status |
|---|---|
| Below 200 | Smells Fresh |
| 200 - 400 | Moderate |
| 400 - 600 | Unhealthy |
| Above 600 | Toxic Zone |

## Results (prototype, controlled outdoor test)

- Fill-level accuracy of about **92-95%**, with an error margin of **±1-2 cm**
- Sensor readings collected every **5 seconds** during testing
- Air-quality changes detected and categorised correctly in test conditions
- Data reached the dashboard with minimal latency and stable network performance
- Solar subsystem kept the prototype running through the test period

![Hardware design](images/hardware-design.png)
<!-- Add: images/hardware-design.png (Figure 2 from the paper) -->

## Tech Stack

- **Firmware:** Arduino IDE (C/C++) on ESP8266
- **Cloud:** Firebase Realtime Database
- **Frontend:** HTML, CSS, JavaScript

## Repository Structure

```
sensebin-smart-dustbin/
├── firmware/      # NodeMCU Arduino sketch
├── dashboard/     # Web dashboard (HTML, CSS, JS)
├── images/        # Architecture, circuit and dashboard screenshots
├── docs/          # Research paper (PDF)
└── README.md
```

## Getting Started

1. **Clone the repo**
   ```bash
   git clone https://github.com/om-3531/sensebin-smart-dustbin.git
   ```
2. **Wire the hardware** as shown in the circuit diagram (`images/hardware-design.png`).
3. **Create a Firebase project** and enable Realtime Database.
4. **Add your credentials locally.** Copy the example config file and fill in your Wi-Fi and Firebase details. Never commit real keys or passwords to GitHub.
5. **Upload the sketch** in `firmware/` to the NodeMCU using Arduino IDE.
6. **Open the dashboard** in `dashboard/` with your Firebase web config.

## Future Work

- AI-based waste generation forecasting from historical data
- Centralised smart-city platform for many bins
- Automatic notification of collection vehicles at critical fill level
- GSM (SIM800/SIM808) support for areas without Wi-Fi
- Automatic sensor calibration for temperature and humidity changes
- Blockchain-based secure storage of waste data

## Research Paper

**SenseBin: IoT-Based Solar-Powered Smart Dustbin for Real-Time Waste Level and Gas Smell Detection**
Dr. Patlolla Venkat Reddy, Om Ganesh Nagare, Siddhi Bapusaheb Bothe, Nipun Pankaj Chaudhari, Ishwari Chandgude
Sanjivani University, Kopargaon, India. IC-ECBE 2026.

The paper is in [`docs/`](docs/).

## Authors

- **Om Ganesh Nagare**: [LinkedIn](https://linkedin.com/in/om-nagare) · omnagare117@gmail.com
- Dr. Patlolla Venkat Reddy (guide), Siddhi Bothe, Nipun Chaudhari, Ishwari Chandgude

## License

Add a license (for example MIT) before making the repository public.

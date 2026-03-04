# Enhanced AstroShell Dome Driver and FailSafe Lunatico Cloudwatcher Solo Network integration

Important: see also the [Readme](https://github.com/joergs-git/astroshell/blob/main/README.md) for some more information about this project

All in all this code is a kind of branch of the original code from AstroShell which wasn't really fancy in my opinion.
Additionally all in all I wanted to make sure, that my dome is always - in any case closing automatically when a drop of rain approaches or in case I am not able to detect rain at all. Just not to risk anything. Fail safe to say.

There is also a ASCOM Driver available from AstroShell e.g. for usage with NINA etc. but
I don't use it at all as I don't see any advantages specially of some flaws in the implementation.
So I prefered using some shell-scripts with curl instead for this specific part. They are provided in this project as well.

Additionally I added some smart checks and logics so both, the Astroshell Controller and Lunatic Astro Cloudwatcher Solo directly interact with each other. I am not using the "cloud sensor" pins on the controller's board as I prefer the Ethernet Cable instead. Additionally the Solo's Relay output is not fail-safe at all.  So I found a better way I think.

Also I am recording the motor run time duration for each motor in opening/close and collect this including outside temperature to get a correlation of runtime changes due to different motor oil viscosity to adapt motor timeouts in case an end switch breaks or so.

---

## What's New in v4.0 — Safety Sensor Enhancement

Version 4.0 adds two sensors and a bunch of safety logic that I've been wanting for a while:

### Temperature-Based Dynamic Motor Timeout

The motor runtime varies quite a bit with temperature — cold motor oil is thicker and the motors run slower. I collected 253 motor cycles between -1.6°C and 22.6°C using the batch runner and derived a linear regression model from that data. Now instead of a fixed 107-second timeout, the firmware computes a temperature-appropriate timeout for each motor and direction. If the DS18B20 sensor fails, it falls back to the safe static timeout.

### Frozen Dome Detection

This was the main motivation for v4.0. In winter, the dome halves can freeze together at the top. When you open, the motor pushes the bottom apart but the top stays stuck. When the frost releases later — crash. The VL53L0X Time-of-Flight sensor measures the gap between the dome halves. After 4 seconds of opening, it checks if the gap actually increased. If not:

1. Motor stops immediately
2. Waits 20 seconds (gravity might pull the halves apart)
3. If gravity worked — resume opening
4. If still frozen — reverse to close, wait, retry
5. After 3 failed attempts — lockout all open commands
6. Pushover notification so I know what's happening
7. Unlock via web UI when I've dealt with the ice

### Event Notifications

The Arduino now pushes safety events to the Cloudwatcher Solo which forwards them as Pushover alerts. Events include frozen dome attempts, lockouts, sensor failures, and conflicting signals (when limit switches and ToF sensor disagree). Each event includes the current temperature and ToF distance.

### Sensor Resilience

Both sensors support hot-plug — you can unplug and reconnect them without rebooting. If a sensor fails, everything it depends on gracefully disables. The system behaves identically to v3.3 with no sensors connected.

---

## Motor Tick Statistics Collection

To collect enough data points for the dynamic timeout regression model, I wrote a batch runner script (`motortick-statistic-batchrun.sh`) that automates the dome cycling. It runs on the Cloudwatcher Solo Pi and repeatedly opens and closes the dome — one "run" means: start at closed endpoints → open → close back to endpoints. Default is 20 runs per session.

Rest periods between direction changes are **randomized between 5 and 30 minutes**. Short rests keep the motor oil warm, long rests let it cool to ambient — this gives data points across the full oil viscosity/temperature curve. The script verifies that both shutters actually reach their limit switch endpoints after every move by parsing the Arduino's web page. If any shutter ends up in an intermediate position, it sends a Pushover alert and the run doesn't count.

Weather is only checked before opening (closing is always safe). During the open rest the script monitors rain every 60 seconds. If rain starts, the dome closes immediately. If the rain checker or someone manually closes the dome during a rest period, the script detects it and moves on gracefully. Every Pushover notification includes "Run X/Y" so you always know where you are. Ctrl+C closes the dome safely and sends a summary.

---

## Hardware Setup (v4.0)

| Component | Pin(s) | Notes |
|-----------|--------|-------|
| Motors (M1, M2) | 3, 5, 6, 9 | DC motors with PWM soft-start |
| Limit switches | 0, 1, 2, 7 | Pins 0/1 conflict with Serial |
| Buttons | A2-A5, 8 | Shutter controls + emergency STOP |
| DS18B20 temp probe | 22 | 4.7kΩ pullup to 5V required (5.1kΩ also works) |
| VL53L0X ToF sensor | 20 (SDA), 21 (SCL) | I2C, mount across dome gap |
| Ethernet shield | SPI | W5100 or W5500 |

All new sensor pins (22, 20, 21) are MEGA-exclusive — they don't exist on Arduino UNO, so there's zero risk of conflicting with the original hardwired connections.

---

## Web Interface

The web UI shows everything at a glance: shutter states, motor activity, sensor readings, dynamic timeout values, frozen dome status, and event history. It auto-refreshes every 10 seconds and works fine on phones.

### Commands

| Command | Action |
|---------|--------|
| `/?$1` / `/?$2` | CLOSE / OPEN Shutter 1 (East) |
| `/?$3` / `/?$4` | CLOSE / OPEN Shutter 2 (West) |
| `/?$5` | Emergency STOP |
| `/?$S` | Status (plain text: OPEN/CLOSED) |
| `/?$L` | Toggle tick logging (default: ON) |
| `/?$U` | Unlock dome from frozen lockout |
| `/?$C` | Calibrate ToF baseline (dome must be closed) |

---

## Tested & Verified

All v4.0 features were lab-tested on real hardware with a structured 13-step test workflow. Five bugs were found and fixed during testing:

1. **Sensor hot-plug** — sensors stayed disconnected after replug (fixed: 30s periodic bus re-scan)
2. **DS18B20 startup delay** — sensor not detected at boot (fixed: 100ms power-on delay)
3. **Frozen detection display** — showed wrong state when sensor unplugged (fixed: connection check)
4. **ISR race condition** — frozen dome never detected motor starts (fixed: independent tracking variables)
5. **URL encoding** — event strings with spaces caused HTTP 400 (fixed: buffer-based encoding)

---

## Overall Status

The Cloudwatcher Solo is constantly checking if the dome is available and responding and also checking if it's open or closed and if after rain-alert the dome is closed within around 2-3 minutes after issueing this command. So all in all not much missing. The whole setup is running since a year with a lot of openings and closings and astro photo sessions. Even if the windows computer is "freezing" or shutting down, I don't have to worry about rainy clouds as all worked super smoothly. With v4.0, I also don't have to worry about frozen domes in winter anymore.

![](https://github.com/joergs-git/astroshell/blob/main/astroshell-domecontrollerv4.png)
![](https://github.com/joergs-git/astroshell/blob/main/astroshell-domecontrollerrev4-details.png)
![](https://github.com/joergs-git/astroshell/blob/main/dome.jpeg)

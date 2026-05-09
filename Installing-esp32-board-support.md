# Installing ESP32 Board Support

Before building ESP32 Marauder firmware, you must install ESP32 board support in Arduino IDE.

---

# Open Arduino IDE

Launch:

```text
Arduino IDE 1.8.19
```

---

# Add ESP32 Board Manager URL

Open:

```text
File → Preferences
```

Find:

```text
Additional Boards Manager URLs
```

Add this URL:

```text
https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json
```

Click:

```text
OK
```

---

# Install ESP32 Boards

Open:

```text
Tools → Board → Boards Manager
```

Search for:

```text
esp32
```

Install:

```text
ESP32 by Espressif Systems
```

Wait for installation to finish.

---

# Selecting Your Board

After installation:

Open:

```text
Tools → Board
```

Recommended board:

```text
ESP32 Dev Module
```

Some builds may require different board selections depending on hardware.

---

# Recommended Settings

Example settings:

```text
Board: ESP32 Dev Module
Flash Frequency: 80MHz
Partition Scheme: Huge APP
Upload Speed: 921600
```

---

# Testing Installation

You can verify installation by checking if ESP32 boards appear inside:

```text
Tools → Board
```

If they appear, ESP32 support was installed correctly.

---

# Common Problems

## Boards Not Appearing

Restart Arduino IDE.

---

## Download Errors

Check:
- Internet connection
- Firewall
- Antivirus

---

# Next Step

Continue to:
- Installing required libraries
- Opening the project
- Building firmware
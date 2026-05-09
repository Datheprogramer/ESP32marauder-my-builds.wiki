# Opening The Project

This section explains how to open and prepare the ESP32 Marauder project in Arduino IDE.

---

# Download The Repository

You can either:

## Clone Using Git


or

## Download ZIP

1. Open the repository page
2. Click:

```text
Code → Download ZIP
```

3. Extract the ZIP file

find your prefered version (rn there are 3 versions v0.13.9, 1.11.1, 1.12.1 is recomended)

---

# Open The Project

Inside the project folder, locate the main `.ino` file.

Example:

```text
esp32_marauder.ino
```

Double-click the `.ino` file or open it manually from Arduino IDE.

---

# Open From Arduino IDE

Inside Arduino IDE:

```text
File → Open
```

Navigate to the project folder and select the `.ino` file.

---

# Folder Structure

Make sure all project files remain inside the same folder.

Example:

```text
ESP32Marauder/
├── esp32_marauder.ino
├── modules/
├── configs/
├── libraries/
└── other files...
```

Do not move files out of the project folder.

---

# Select Your Board

Open:

```text
Tools → Board
```

Recommended:

```text
ESP32 Dev Module
```

---

# Select COM Port

Connect your ESP32 board using USB.

Then open:

```text
Tools → Port
```

Select the correct COM port.

Example:

```text
COM3
```

or on Linux:

```text
/dev/ttyUSB0
```

---

# Before Compiling

Make sure:
- ESP32 board support is installed
- Required libraries are installed
- Correct board is selected
- Correct COM port is selected

---

# Next Step

Continue to:
- Installing libraries
- Configuring TFT display
- Building firmware
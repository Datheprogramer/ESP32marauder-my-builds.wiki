# Installing Required Libraries

ESP32 Marauder requires additional libraries to compile correctly.

> Libraries are **not included** in this repository.

---

# Download Libraries

Download the official ESP32 Marauder libraries here:

[ESP32 Marauder Libraries](https://github.com/justcallmekoko/ESP32Marauder/tree/master/esp32_marauder/libraries)

---

# Extract Libraries

After downloading:

1. Extract the ZIP file
2. Locate the `libraries` folder

Example:

```text
esp32_marauder/libraries
```

---

# Arduino Libraries Folder

Move all required libraries into your Arduino libraries directory.

Default locations:

## Windows

```text
Documents/Arduino/libraries
```

## Linux

```text
~/Arduino/libraries
```

## macOS

```text
~/Documents/Arduino/libraries
```

---

# Correct Installation Example

Example structure:

```text
Arduino/
└── libraries/
    ├── TFT_eSPI/
    ├── ArduinoJson/
    ├── SD/
    └── other libraries...
```

Do not place libraries inside another nested folder.

Incorrect:

```text
libraries/TFT_eSPI-main/TFT_eSPI
```

Correct:

```text
libraries/TFT_eSPI
```

---

# Restart Arduino IDE

After installing libraries:

1. Close Arduino IDE
2. Reopen Arduino IDE

This refreshes installed libraries.

---

# Testing Libraries

Open the project and compile:

```text
Sketch → Verify/Compile
```

If no missing library errors appear, installation succeeded.

---

# Common Problems

## No Such File Or Directory

Example:

```text
fatal error: TFT_eSPI.h: No such file or directory
```

This means:
- A required library is missing
- A library is installed incorrectly

---

## Wrong Library Version

Some newer library versions may break older builds.

Use recommended versions whenever possible.

---

# Next Step

Continue to:
- Configuring TFT display
- Compiling firmware
- Uploading firmware
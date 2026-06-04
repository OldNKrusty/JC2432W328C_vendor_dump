# Guition JC2432W328C — Configuration & Setup Guide

A clean, no‑nonsense guide for getting the **Guition JC2432W328C** ESP32 HMI board working with Arduino IDE. This board is powerful, but the vendor documentation is minimal. This repo fixes that. If you follow this guide exactly, your board will boot, the TFT will draw, and the CST820 touch will work on the first try.  Everything that follows is what I had to do to get this board working correctly and to be able to reliably upload via Arduino IDE.

---

## 1. Board Summary — ESP32 2.8" TFT + CST820 Touch (XH‑32S Module)

### Module
- Shield is labeled **“XH‑32S”** but uses the standard **ESP32‑WROOM‑32** pinout.
- All GPIO mappings match the official WROOM datasheet.

### Display (TFT over SPI)
- MOSI = **GPIO23**
- MISO = **GPIO19**
- SCK  = **GPIO18**
- CS   = **GPIO5**
- DC   = **GPIO27**
- RST  = **GPIO33**
- BL   = **GPIO25** (PWM‑capable)

### Touch (CST820 over I²C)
- SDA = **GPIO33**
- SCL = **GPIO32**
- INT = *not required*
- RST = *not required*

### On‑Board Sensors / Features
- **LDR (photoresistor)** = GPIO34 (ADC1, input‑only)  
- **Alternate ADC Input (Thermistor, etc.)** = GPIO35 (ADC1, input‑only)  
- **RGB LED (active LOW)**  
  - Red = GPIO4  
  - Green = GPIO16  
  - Blue = GPIO17  

### Available Pins
- **GPIO21** = free GPIO  
- **GPIO22** = free GPIO  
- **GPIO34** = LDR ADC  
- **GPIO35** = Alternate ADC  
- **GPIO4/16/17** = usable but tied to RGB LED  

### Reserved Pins
- **GPIO6–11** = SPI flash (do not use)  
- **GPIO36/39** = ADC1 but not broken out  

---

## 2. Required Software

- **Arduino IDE:** 1.8.19  
- **ESP32 Core:** 2.0.17  
- **TFT_eSPI Library:** 2.4.61  
- **CST820 Driver:** included in this repo (inside the `libraries/` folder)

Do **not** install any CST820 library from Library Manager.  
Use the vendor‑supplied files included in this repository.

---

## 3. Included Libraries Folder (Pulled From Vendor Files)

This repository includes the **entire vendor‑supplied `libraries/` folder**, exactly as it exists on my working development system.  
It contains:

- CST820 touch driver  
- TFT initialization files  
- Vendor configuration headers  
- All required subfolders and assets  
- Everything needed to compile the project without hunting for external files  

### How to install the included libraries

1. Download or clone this repository  
2. Copy the entire `libraries/` folder into your Arduino project directory:

```
Documents\Arduino\libraries
```

3. Restart the Arduino IDE

This ensures you have the **exact same library versions and structure** used to develop and test this project.

---

## 4. Project Folder Structure

Your Arduino sketch folder should look like this:

```
Documents/Arduino/Projects/Your_Project_Name/
    Your_Project_Name.ino
    (any additional .h/.cpp files you create)
```

You also need to manually copy `CST820.h` and `CST820.cpp` into /Arduino/Projects/Your_Project_Name folder.

---

## 5. TFT_eSPI Configuration

Edit:

```
Documents/Arduino/libraries/TFT_eSPI/User_Setup.h
```

Set these pins:

```cpp
#define TFT_MOSI 23
#define TFT_MISO 19
#define TFT_SCLK 18
#define TFT_CS   5
#define TFT_DC   27
#define TFT_RST  33
#define TFT_BL   25
```

---

## 6. CST820 Touch Driver (Installed via Included Libraries Folder)

The correct CST820 driver is included in:

```
Documents/Arduino/libraries/CST820/
```
Copy CST820.h and CST820.cpp into /Arduino/Projects/Your_Project_Name

### Usage Example

```cpp
#include <Wire.h>
#include <CST820.h>

CST820 touch(33, 32, -1, -1); // SDA, SCL, RST, INT

void setup() {
    Wire.begin(33, 32);
    touch.begin();
}

void loop() {
    uint16_t x, y;
    uint8_t gesture;

    if (touch.getTouch(&x, &y, &gesture)) {
        // x, y contain valid coordinates
    }
}
```

---

## 7. Arduino Tools Settings (Required)

These settings are required for reliable flashing and stable operation.

### Board
- **ESP32 Dev Module**

### Upload / CPU / Flash
- **Upload Speed:** 115200  
- **CPU Frequency:** 240MHz (WiFi/BT)  
- **Flash Frequency:** 80MHz  
- **Flash Mode:** QIO  
- **Flash Size:** 4MB (32Mb)**

### Partition Scheme
- **Default 4MB with spiffs (1.2MB APP / 1.5MB SPIFFS)**

### Debug / Boot / Misc
- **Core Debug Level:** None  
- **PSRAM:** Disabled  
- **Arduino Runs On:** Core 1  
- **Events Run On:** Core 1  
- **Erase All Flash Before Sketch Upload:** Enabled  
- **JTAG Adapter:** Disabled  

---

## 8. Quick Start — Follow These Steps

1. Install **Arduino IDE 1.8.19**  
2. Install **ESP32 core 2.0.17**  
3. Install **TFT_eSPI 2.4.61**  
4. Copy the included `libraries/` folder into your Arduino libraries directory  
5. Edit `User_Setup.h` with the correct pins  
6. Set all Tools menu options exactly as listed  
7. Open the `.ino` file  
8. Click **Upload**  
9. TFT + Touch should now work  

---

## 9. Troubleshooting

### White Screen
- Incorrect `User_Setup.h`  
- Wrong ESP32 core version  
- Wrong flash mode  

### Touch Not Working
- SDA/SCL swapped  
- Missing vendor CST820 files  
- Using the wrong CST820 library  

### Upload Fails
- Keep Upload Speed at 115200  
- Ensure “Erase Flash Before Upload” is enabled  
- Try a different USB cable  

---

## 10. Purpose of This Repo

- A vendor‑quality reference for this board  
- A template for future projects  
- A permanent record of all reverse‑engineered details  
- A guide to prevent others from suffering the same bring‑up pain

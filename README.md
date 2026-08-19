# 🚀 Custom ESP32-CAM Streaming & LCD Display

## 📝 Overview
✨ **AI Generated** ✨

This repository contains customized firmware sketches for the **ESP32-CAM (AI-Thinker)** module. It provides a robust foundation for building high-performance MJPEG video streaming web servers over a local WiFi network. 

The project includes two primary variations:
1. **`Custom_ESP32_Cam.ino`**: A highly optimized MJPEG streaming server designed for maximum framerate and stability, featuring brownout detection bypasses and optimized PSRAM memory allocation.
2. **`ESp32_cam_LCD_16x2.ino`**: An enhanced version of the streaming server that integrates seamlessly with an external **I2C 16x2 LCD display**. This variation solves the common "headless" issue with ESP32-CAMs by dynamically broadcasting the network SSID and the dynamically assigned local IP address directly on the LCD screen, making it incredibly easy to locate the video feed URL.

## 🛠️ Tech Stack
- **Type:** ESP32 C++ / IoT Video Streaming & Hardware UI
- **Key Components:** `Custom_ESP32_Cam.ino`, `ESp32_cam_LCD_16x2.ino`
- **Hardware Integrations:** ESP32-CAM (OV2640), 16x2 I2C LCD display
- **Libraries:** `esp_camera.h`, `esp_http_server.h`, `LiquidCrystal_I2C`, `Wire.h`

## ⚙️ Setup & Usage
- Open the `.ino` files using the **Arduino IDE**.
- Ensure you have the **ESP32 Board Support Package** installed.
- ⚠️ **WiFi Setup:** Modify the `ssid` and `password` variables in the sketch to match your local WiFi network credentials.
- **Hardware Wiring (For the LCD version):**
  - **SDA** \u2192 GPIO 14 (Avoids conflict with camera pins)
  - **SCL** \u2192 GPIO 15
- **Flashing:** Use an FTDI programmer (since the ESP32-CAM lacks a built-in USB-to-Serial chip). Ensure GPIO 0 is grounded during programming.
- **Viewing the Stream:** Once booted, the IP address will be printed to the Serial Monitor (or the LCD). Open a web browser and navigate to `http://<YOUR_IP_ADDRESS>` to view the live video feed.

---
<div align="center">
  <h3>Developed by <b>Pixio Innovation</b></h3>
  <p><i>Coded By Navii</i></p>
</div>

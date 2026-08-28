# ⚡ Quick Start Guide - 5 Minutes to Flight!

## Step 1: Hardware Setup (2 minutes)

1. **Connect the MPU6050 to ESP32:**
   ```
   MPU6050 VCC    → ESP32 3.3V
   MPU6050 GND    → ESP32 GND
   MPU6050 SDA    → ESP32 GPIO21
   MPU6050 SCL    → ESP32 GPIO22
   ```

2. **Connect ESP32 to your computer via USB cable**

## Step 2: Software Installation (2 minutes)

### 2a. Install Arduino IDE
- Download from: https://www.arduino.cc/en/software
- Install and launch

### 2b. Add ESP32 Board Support
1. Go to **File → Preferences**
2. In "Additional Board Manager URLs", paste:
   ```
   https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json
   ```
3. Click **OK**
4. Go to **Tools → Board → Boards Manager**
5. Search for "esp32" and install

### 2c. Install Libraries
1. Go to **Sketch → Include Library → Manage Libraries**
2. Search and install:
   - **MPU6050** (by InvenSense)
   - **WebSockets** (by Markus Sattler)
3. Click Install for each

## Step 3: Upload Code (1 minute)

1. Open `firmware/esp32_mpu6050_websocket.ino` in Arduino IDE
2. **Tools → Board** → Select **ESP32 Dev Module**
3. **Tools → Port** → Select your COM port
4. Click **Upload** (→ button)
5. Wait for "Done uploading" message

## Step 4: Connect & Launch (1 minute)

### 4a. Connect to WiFi
1. Open your laptop's WiFi settings
2. Look for network: **ESP32_Plane**
3. Connect with password: **12345678**

### 4b. Open Web Interface
1. Open any web browser
2. Navigate to: `http://192.168.4.1`
3. You should see a 3D airplane on a blue sky!

## ✈️ You're flying!

**Now tilt your ESP32:**
- **Left/Right** = Roll (airplane banks)
- **Forward/Back** = Pitch (airplane nose up/down)
- **Twist** = Yaw (airplane spins)

---

## 🆘 Troubleshooting

### "MPU6050 connection failed"
- **Check wiring**: SDA on GPIO21, SCL on GPIO22
- **Verify 3.3V power** is reaching the sensor
- **Try I2C Scanner**: Use Arduino's I2C Scanner to verify the sensor is detected

### "Can't connect to WiFi"
- **Verify SSID and password** match in the code (default: ESP32_Plane / 12345678)
- **Move closer** to the ESP32
- **Restart ESP32**: Press reset button

### "Browser page won't load"
- **Try these URLs in order:**
  1. `http://192.168.4.1`
  2. `http://192.168.4.1:80`
  3. Check if you're on the correct WiFi network

### "Airplane doesn't move"
- **Keep the ESP32 still for 2 seconds** after power-on (calibration)
- **Tilt it significantly** (don't make small movements)
- **Open browser console** (F12 → Console) to check for WebSocket errors

---

## 📱 Tips

1. **Move your ESP32 slowly and smoothly** for better control
2. **Calibrate every time you power on** - keep it still for 2 seconds
3. **Don't tilt too far** - stay within ±90 degrees

---

## 🚀 Next Steps

- Try the **advanced example** (`examples/advanced_plane.ino`) for flight physics!
- Read **configuration.md** to customize WiFi, ports, and filter settings
- Check **README.md** for full documentation

---

**Enjoy your 3D Plane Controller! ✈️🚁🛩️**

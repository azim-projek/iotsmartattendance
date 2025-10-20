# 🏫 IoT-Based Student Attendance System (ESP32 + RFID + Google Sheets + Telegram)

This project is an **IoT-based student attendance system** that uses an **ESP32**, **RFID reader (MFRC522)**, and a **20x4 LCD** to automatically record student attendance.  
It sends data to **Google Sheets** and notifies via **Telegram** if a student arrives late (after 9:00 AM).

---

## ✨ Features
- ✅ Read RFID cards to identify students  
- ✅ Display student name, ID, date, and time on the LCD  
- ✅ Record attendance data to Google Sheets in real time  
- ✅ Detect and flag students who arrive late  
- ✅ Send Telegram notifications for late arrivals  
- ✅ Enable or disable the system using a push button  

---

## 🧰 Components Used
| Component | Description |
|------------|-------------|
| ESP32 | Main microcontroller with Wi-Fi |
| MFRC522 RFID Reader | Reads RFID tags/cards |
| RFID Tags/Cards | Used by students for attendance |
| 20x4 I2C LCD | Displays name, ID, date, and time |
| Push Button | Toggles system ON/OFF |
| Breadboard & Jumpers | For circuit connection |

---

## ⚙️ Pin Connections

| Component | ESP32 Pin |
|------------|------------|
| MFRC522 SDA | 21 |
| MFRC522 RST | 22 |
| LCD (I2C) SDA | 21 |
| LCD (I2C) SCL | 22 |
| Button | D5 (GPIO 5) |
| VCC | 3.3V |
| GND | GND |

> ⚠️ Note: Adjust the pins if using different connections.

---

## 🌐 Cloud Services

### 1. **Google Sheets Setup**
1. Create a new Google Sheet.
2. Open **Extensions → Apps Script**.
3. Paste your Google Apps Script that handles form data from ESP32.
4. Deploy the script as a **web app** and copy its URL.
5. Replace the URL in the code:
   ```cpp
   String googleScriptURL = "YOUR_SCRIPT_URL_HERE";

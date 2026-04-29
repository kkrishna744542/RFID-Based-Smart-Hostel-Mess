# RFID Attendance System (Hostel & Mess)

A real-time attendance management system using ESP8266 microcontrollers, RFID technology, and a Firebase-backed web dashboard.

## 🚀 Features
* [cite_start]**Dual Mode Tracking:** Separate hardware and logic for Hostel (Entry/Exit) and Mess (Meal slots)[cite: 148, 167].
* [cite_start]**Live Dashboard:** Real-time data synchronization using Firebase Realtime Database.
* [cite_start]**Automated Analytics:** Tracks late entries, absent students, and meal consumption patterns[cite: 122, 123].
* [cite_start]**Report Generation:** Export logs to CSV for Hostel, Mess, and Student records[cite: 124, 128, 131].
* [cite_start]**Hardware Integration:** Includes OLED display feedback, buzzer alerts, and LED indicators[cite: 292, 301, 302].

## 🛠️ Hardware Requirements
* [cite_start]NodeMCU (ESP8266) [cite: 290]
* [cite_start]MFRC522 RFID Module [cite: 292]
* [cite_start]SSD1306 OLED Display (128x64) [cite: 293]
* [cite_start]Passive Buzzer & LEDs [cite: 292]

## 💻 Tech Stack
* [cite_start]**Frontend:** HTML5, CSS3 (Grid/Flexbox), JavaScript (ES6+)[cite: 1, 154].
* [cite_start]**Backend:** Firebase Realtime Database[cite: 145].
* [cite_start]**Firmware:** C++ (Arduino IDE) with ESP8266 core.

## 🔧 Setup
1.  [cite_start]**Firebase:** Create a project and replace `firebaseConfig` in `index.html` with your credentials[cite: 145].
2.  [cite_start]**Firmware:** Update `WIFI_SSID`, `WIFI_PASSWORD`, `API_KEY`, and `DATABASE_URL` in the `.txt` code files[cite: 290, 315, 338].
3.  [cite_start]**Hardware:** Wire the components according to the pin mapping in `hostel.txt`[cite: 292].

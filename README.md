# 💊 Smart Medicine Dispenser System (IoT)

An IoT-based Smart Medicine Dispenser designed to help patients take medicines on time.  
The system uses NodeMCU (ESP8266), Servo Motors, and Blynk Cloud for real-time monitoring, alerts, and control.

---

## 🚀 Features

- ⏰ Automatic medicine reminders (Morning, Afternoon, Night)
- 🔔 Buzzer alert at scheduled time
- ⏳ 20-second confirmation window using push button
- ✅ If button pressed → Medicine Taken
- ❌ If not pressed → Medicine Missed
- 📲 Real-time status on Blynk Dashboard
- 📧 Email & Push Notification alerts
- ⚙️ Manual control via mobile app
- 💡 LED indication for active medicine box
- 🔄 Configurable timings from Blynk

---

## 🛠️ Hardware Components

- NodeMCU (ESP8266)
- Servo Motors (3x)
- Push Button
- Buzzer
- LEDs (3x)
- Jumper Wires
- Power Supply (5V external recommended)

---

## 🧠 Working Principle

1. The system fetches real-time time using NTP.
2. At scheduled times, a buzzer alert is triggered.
3. User has 20 seconds to press the button.
4. If button is pressed:
   - Selected medicine boxes open
   - Status → "Medicine Taken"
5. If not pressed:
   - No box opens
   - Status → "Medicine Missed"
6. Notifications are sent via Blynk (Push + Email).

---

## 📲 Blynk Setup

- Create Template in Blynk
- Add Datastreams (V1–V20)
- Create Event:
  - Event Name: `medicine_alert`
  - Enable: Push Notification + Email
  - Message: `{EVENT_VALUE}`

---

## 💻 Technologies Used

- Arduino IDE
- ESP8266 (NodeMCU)
- Blynk IoT Platform
- Embedded C++

---

## 📸 Project Demo
<img width="1536" height="1024" alt="WhatsApp Image 2026-04-20 at 1 33 58 PM" src="https://github.com/user-attachments/assets/ad73645b-4d4b-4743-89ac-87001befcddc" />

<img width="1600" height="876" alt="WhatsApp Image 2026-04-19 at 8 18 26 PM" src="https://github.com/user-attachments/assets/fb613f3b-255f-4ccf-8b7b-cc76401e536e" />

<img width="1280" height="960" alt="WhatsApp Image 2026-04-20 at 1 33 58 PM (1)" src="https://github.com/user-attachments/assets/299c7614-6b4b-4aed-8cb0-5f221074d550" />

<img width="1280" height="960" alt="WhatsApp Image 2026-04-20 at 1 33 58 PM (2)" src="https://github.com/user-attachments/assets/3fd5cbf6-2f22-4285-915b-dd9a101e8e68" />



---

## 📌 Future Improvements

- RTC Module for offline use
- Voice assistant integration
- Mobile app notifications with history tracking
- Multiple user support

---

## 👨‍💻 Author  
Rohit Negi & Mayank Aneja

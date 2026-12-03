# Smart Blind Stick

An IoT-based assistive navigation system designed to help visually impaired individuals detect obstacles,puddles so they can avoid stepping into water and receive emergency assistance through location sharing.

## Project Overview

The Smart Blind Stick combines embedded hardware, Bluetooth communication, a web interface, and Firebase to provide obstacle detection and emergency location sharing.

## Features

- **Obstacle Detection:** Uses ultrasonic sensors to detect nearby obstacles.
- **Water Detection:** Detects water using a water sensor.
- **Emergency Button:** Allows the user to trigger an emergency alert.
- **Bluetooth Communication:** Connects the smart stick to an Android phone.
- **Live Location Sharing:** Uses the phone's location to share the user's coordinates.
- **Caretaker Dashboard:** A web-based interface for receiving emergency alerts and viewing location information.
- **Firebase Integration:** Uses Firebase Realtime Database for communication between the user interface and caretaker dashboard.

## Technologies Used

- ESP32
- Arduino IDE / Embedded C++
- HTML
- CSS
- JavaScript
- Bluetooth Low Energy (BLE)
- Firebase Realtime Database
- Netlify

## Project Structure

```text
smart_blind_stick/
│
├── index.html
├── caretaker.html
├── style.css
├── script.js
├── sender.js
├── firebase.js
├── smart_blind_stick.ino
├── .gitignore
└── README.md
```

## System Architecture

1. The ESP32-based smart stick detects obstacles and water.
2. The emergency button triggers an alert.
3. The phone communicates with the stick through Bluetooth.
4. The phone obtains its location.
5. Firebase facilitates communication with the caretaker dashboard.
6. The caretaker can view the emergency alert and shared location.

## Future Improvements

- Implement stronger Firebase security and authentication.
- Improve emergency notification reliability.
- Optimize sensor accuracy and response time.
- Enhance the caretaker dashboard and user interface.

## Project Status

Developed as an IoT-based assistive technology project. Further improvements and testing are ongoing.

# Touch Sense for Projector

## Project Overview
Touch Sense for Projector is an interactive projector system developed using ESP32 and ESP32-CAM. It detects a laser dot on a projected surface and communicates its coordinates wirelessly for interactive control.

## System Architecture

### 1. ESP32-CAM – Server
- Captures images of the projected surface.
- Processes images to identify the laser dot.
- Creates a Wi-Fi access point.
- Hosts a web server to provide real-time coordinates.
- Sends X and Y coordinates through HTTP communication.

### 2. ESP32 – Client
- Connects to the ESP32-CAM Wi-Fi access point.
- Requests coordinates from the camera server.
- Receives X and Y coordinate values.
- Displays received coordinates through the Serial Monitor.

## Technologies Used
- ESP32
- ESP32-CAM
- Arduino IDE
- Embedded C/C++
- Wi-Fi Communication
- HTTP Protocol
- Image Processing

## Key Features
- Touch-based projector interaction.
- Laser dot detection.
- Real-time coordinate tracking.
- Wireless communication between ESP32 devices.
- Interactive display control.

## Project Files
- `ESP32_Client.ino`
- `ESP32_CAM_Server.ino`
- `Physical_Setup_and_Calibration.txt`

## Objective
To develop an interactive projector system that enables touch-based interaction through image processing and wireless communication.

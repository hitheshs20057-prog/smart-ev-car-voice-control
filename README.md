# Smart EV Car with Voice Assistant and Voice Control

**Freelance project.** A small electric car prototype designed to be controlled by voice. A Raspberry Pi runs the voice assistant and dashboard screen, and an ESP32 drives the motors.

![Smart EV car prototype with Raspberry Pi, microphone and dashboard screen](images/smart-ev-car-prototype.jpg)

## Features

- **Voice control:** spoken commands move the car
- **Voice assistant:** listens through a USB microphone
- **Dashboard screen:** a display in a custom housing, like the centre screen in a real EV
- **Four-wheel electric drive** on a transparent chassis
- **Two controllers:** the Raspberry Pi handles voice and display, and the ESP32 handles the motors

## Drive system

![Chassis with ESP32, two motor drivers and mecanum wheels](images/mecanum-chassis.jpg)

## Voice assistant and dashboard

![Raspberry Pi connected to the dashboard screen, starting Raspberry Pi OS](images/raspberry-pi-dashboard.jpg)

## Hardware

| Part | Purpose |
|---|---|
| Raspberry Pi 4B | Voice assistant and dashboard |
| ESP32 on an expansion board | Motor control |
| 2 high-current motor drivers (BTS7960 type) | Drive the motors |
| 4 geared DC motors | Four-wheel drive |
| 4 mecanum wheels | Movement |
| USB microphone | Voice input |
| TFT display in a custom housing | Dashboard |
| Rechargeable cells and holder | Power |

## How it works

```mermaid
flowchart LR
    A[Spoken command] --> B[USB microphone]
    B --> C[Raspberry Pi voice assistant]
    C --> D[Dashboard screen]
    C --> E[ESP32]
    E --> F[Motor drivers]
    F --> G[Four motors and wheels]
```

## Build in progress

![Car, screen, Raspberry Pi and microphone on the workbench](images/workbench-build.jpg)

## Skills used

Raspberry Pi and Linux setup, ESP32 programming, voice interface, motor drivers, display interfacing, power wiring and prototyping.

## Status

Prototype. The photos show the build and wiring stage. Code is not included in this repository.

## Author

Hithesh S Gowda, Electrical and Electronics Engineering, RRCE Bengaluru

## What is a Module?

The iBOAR system is organized into **independent modules (services)** that each handle a specific aspect of the robot’s behavior.  
Modules communicate using **MQTT (Message Queue Telemetry Transport)** - a lightweight publish/subscribe messaging protocol.

- Each module can be developed, tested, and deployed independently.
- Modules communicate by publishing or subscribing to MQTT topics.
- This architecture allows flexibility, fault tolerance, and scalability.

---

## Available Modules

Click on a module below to see its documentation, setup, and usage instructions:

- [MQTT Broker (Mosquitto)](./MQTT-Broker.md)
- [API Service](./API-Service.md)
- [Motor Controller](./Motor-Controller.md)
- [Lidar Controller](./Lidar-Controller.md)
- [Navigation Service](./Navigation-Service.md)

---

## Dependencies

- Linux (tested on Arch)
- MQTT Broker: [Mosquitto](https://mosquitto.org)
- C++ build tools
- Java, Maven, Spring Boot
- [RPLIDAR SDK](https://github.com/Slamtec/rplidar_sdk)
> [!TIP]
> The [first setup](https://github.com/The-Bug-Bashers/iBOARCode/blob/main/setup.sh) script installs all the dependencies automatically.

---

## 📌 Conventions

- Always start the **MQTT Broker first**, then start individual modules.
- Use **named `screen` sessions** so that utility scripts (like [stop.sh](https://github.com/The-Bug-Bashers/iBOARCode/blob/main/stop.sh)) can manage them correctly.
- Each module page provides basic commands for build, run, test, and stop.
- Every dependency is autocratically installed by the [setup.sh](https://github.com/The-Bug-Bashers/iBOARCode/blob/main/start.sh) script
> [!TIP]
> There are scripts which automate the [start](https://github.com/The-Bug-Bashers/iBOARCode/blob/main/start.sh) and [stop](https://github.com/The-Bug-Bashers/iBOARCode/blob/main/stop.sh) process.

---

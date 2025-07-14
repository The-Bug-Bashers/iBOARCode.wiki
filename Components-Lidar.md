# LIDAR: [RPLIDAR A1M8](https://www.slamtec.com/en/Lidar/A1)

## Overview
The RPLIDAR A1M8 is a 360° laser scanner sensor.
- **SDK**: Refer to Slamtec’s [official SDK](https://www.slamtec.com/en/Support#rplidar-a-series) for APIs, examples, and documentation.
- **Testing**: For Testing the functionality of the sensor, use [frame_grabber.exe](https://github.com/Slamtec/rplidar_sdk/releases) on Windows.
> [!TIP]
> In order for Windows to work with the LIDAR:
> 1. Install the [Silicon Labs CP210x USB to UART Bridge drivers](https://www.silabs.com/developer-tools/usb-to-uart-bridge-vcp-drivers).
> 2. Open `Device Manager` -> `Ports (COM & LPT)`.
> 3. Look for `Silicon Labs CP210x USB to UART Bridge` and note the COM port number (e.g., `COM3`).


## Verify connection to Raspberry Pi
Run:
```shell
ls /dev/ttyUSB*
```
You should see something like `/dev/ttyUSB0`.

> [!TIP]
> If you don’t see it, check:
> ```shell
>  dmesg | grep tty
> ```
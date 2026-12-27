**English** | [简体中文](README.md)

# Easy WOL (Remote Wake-on-LAN Controller)

### Project Overview

This project grew out of a practical personal need: when working at the office or traveling, I sometimes need to wake up my home PC remotely to look up files. I built this low-cost remote power-on module using an ESP32. Paired with remote desktop software such as Sunlogin or TeamViewer, it enables remote office access, monitoring, and more.

**Key Features:**

1. Sends Wake-on-LAN (WOL) magic packets to wake the PC, so the module and the PC must be on the same local network segment (same router/LAN).
2. Connects via Wi-Fi—no Ethernet cable required, just a 5V power supply.
3. Communicates through an MQTT relay server so you can wake your PC from anywhere at any time.
4. Works with spare ESP32-S modules, keeping hardware cost extremely low.

### Hardware

**Official Hardware:**

Compact footprint with a 3D-printed enclosure and status indicator LEDs so you can easily monitor operating state.

![Official Hardware Overview](3.Images/en/official_hardware.png)

- **Factory Reset Button**: Hold for more than 3 seconds to clear the saved Wi-Fi credentials.
- **Reset Button**: Short press to reset/reboot the device.

LED Indicator States:

1. Red & blue LEDs slowly blinking together: Searching for and connecting to Wi-Fi
2. Red & blue LEDs rapidly alternating: Waiting for SmartConfig Wi-Fi provisioning
3. Blue LED solid on: Connected to Wi-Fi
4. Red LED blinks once: Communicating once with the server
5. Blue LED flashes rapidly then turns off: Wi-Fi settings reset and disconnected
6. Red LED slowly blinking: Device is not yet authorized and disconnected from the server

**Compatible Third-Party Hardware:**

Any development board built around the ESP32-S core module works, such as ESP32-CAM or ESP-WROOM-32S.

![ESP32-S Module](3.Images/ESP32-S.jpg) ![ESP32-CAM Board](3.Images/ESP32CAM.png) ![ESP-WROOM-32S Dev Board](3.Images/ESP-WROOM-32S.png)

### Software

**ESP32-S Firmware:**

Written in Arduino IDE using the following third-party libraries:
- `WakeOnLan` (sends WOL magic packets)
- `PubSubClient` (MQTT communication)
- `ArduinoJson` (data parsing)

**Remote Control Desktop App:**

Written in PyCharm IDE using the following third-party library:
- `paho-mqtt` (MQTT communication)

### Usage Instructions

**Flashing the ESP32-S Firmware:**

1. Connect the device to your computer's USB port using a USB Type-C cable.
2. Install the matching USB-to-serial driver (the official hardware uses CH340).
3. Press and hold both the `BOOT` and `Reset` buttons on the PCB, release `Reset` first, then release `BOOT` to enter bootloader mode. (Boards with auto-reset do not need this step.)
4. After downloading the repository, open the `ESP32烧录` (ESP32 Flashing) folder and open `烧录指令.txt` (Flashing Command) to copy the flash command.
5. Open Windows Terminal inside the `ESP32烧录` directory and paste the copied command.
6. Replace the COM port number in the command with your device's actual COM port.
7. Press Enter to run the command and flash the firmware.

**Relay Service Duration & Pricing:**

Remote control relies on a cloud MQTT relay server. To cover server hosting and maintenance costs, the service is billed by duration:

| Duration | 7 Days | 6 Months | 1 Year |
|---|---|---|---|
| Price (CNY) | 1.9 | 16.9 | 29.9 |

To renew service time, contact the author on QQ (`1098220238`) with the note `"远程开机精灵"`, or search Taobao for the store `"理科菌的硬件小店"`.

After booting, the device prints its **Device ID** over serial (baud rate `115200`). Service duration is bound to this Device ID—please provide it when renewing.

**Wi-Fi Provisioning:**

1. On startup, the device tries to connect to Wi-Fi. If it fails to connect within 10 seconds, it automatically enters SmartConfig mode.
2. Open WeChat on your phone and search for the mini-program `"一键配网"` (One-Key Wi-Fi Config), shown below.
3. Open the mini-program and switch the protocol to SmartConfig (`SmartConfig配网`).
4. Enter your Wi-Fi SSID and password, then tap the one-key setup button.
5. Once provisioning succeeds, the device connects to your network automatically.
6. **Note:** ESP32 only supports 2.4 GHz Wi-Fi networks (5 GHz networks are not supported).

![WeChat One-Key Wi-Fi Config Mini-Program](3.Images/en/smartconfig_miniprogram.jpg)

**Remote Control Software:**

The desktop utility is straightforward with a single main window:

![EASY-WOL Controller GUI](3.Images/en/control_software.jpg)

1. **MAC-ID**: Enter your Easy WOL module's Device ID (printed over serial at `115200` baud on boot, as shown below).
2. **PC MAC**: Enter the Ethernet MAC address of the target PC you want to wake (as shown below).
3. Click **Refresh** to query the device's online status and remaining service duration.
4. Click **Wake** to send a Wake-on-LAN request for the configured PC MAC address.

![Device ID in Serial Monitor](3.Images/en/mac_id.jpg)

![Finding PC Ethernet MAC Address in Windows Settings](3.Images/en/pc_mac.jpg)

### Additional Configuration

**Network Topology:**

Because Wake-on-LAN packets do not cross subnets, the Easy WOL module and the target PC must be connected to the same router:

![Network Topology Diagram](3.Images/en/network_topology.png)

**PC BIOS Configuration:**

1. BIOS menus vary slightly by motherboard brand. Using an MSI B450M Mortar as an example, repeatedly press `DEL` during boot to enter BIOS.
2. Under **Advanced**, open **Wake Up Event Setup**:

![BIOS Advanced - Wake Up Event Setup](3.Images/en/bios_setting_1.jpg)

3. Change **Resume By PCI-E Device** to **Enabled**:

![BIOS Resume By PCI-E Device Enabled](3.Images/en/bios_setting_2.jpg)

**Windows System Configuration:**

1. Right-click **This PC** on the desktop and select **Manage** to open **Computer Management**.
2. Go to **Device Manager** → **Network adapters** → select your Ethernet controller:

![Windows Computer Management - Device Manager](3.Images/en/windows_config_1.jpg)

3. Right-click the adapter → **Properties** → **Power Management** tab, and check the top two boxes (*Allow the computer to turn off this device to save power* and *Allow this device to wake the computer*):

![Network Adapter Power Management Tab](3.Images/en/windows_config_2.jpg)

4. Switch to the **Advanced** tab and set all wake-related properties (exact names vary slightly by NIC) to **Enabled**:

![Network Adapter Advanced Tab Wake Settings](3.Images/en/windows_config_3.jpg)

### Contributors

1. Lyu Tong (吕桐)

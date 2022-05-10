![ring-mqtt-logo](https://raw.githubusercontent.com/tsightler/ring-mqtt/dev/images/ring-mqtt-logo.png)

## Overview
The ring-mqtt project acts as a bridge that allow alarm, smart lighting and camera devices sold by Ring LLC to be monitored and controlled via MQTT enabling integration with any automation tools that can leverage the open standards based MQTT protocol.  Recent versions also support video streaming by providing an RTSP gateway service that allows any media client supporting the RTSP protocol to connect to a Ring camera livestream or to play back recorded events (Ring Protect subscription required for event recording playback).  Please review the full list of [supported devices and features](#supported-devices-and-features) for more information on current capabilities.

The code is written primarily in JavaScript and leverages the excellent [ring-client-api](https://github.com/dgreif/ring) which communicates with Ring devices via the same API used by the official Ring apps.  For video streaming ring-client-api establishes at WebRTC session and makes the stream available locally via [rtsp-simple-server](https://github.com/aler9/rtsp-simple-server) which can automatically start and stop the stream on-demand.

Home Assistant style automatic MQTT discovery is supported which allows for easy integration with minimal configuration (requires the Home Assistant Mosquitto/MQTT integration to be enabled).  For those using Home Assistant OS, or other supervised Home Assistant installations, there a second small project packaging the official ring-mqtt Docker image as a [Home Assistant Addon](https://github.com/tsightler/ring-mqtt-ha-addon) which allows installing Ring-MQTT directly via the native add-on store capabilities (not HACS).

## Installation
For those not able to use the Home Assistant Addon, the Docker installation method is highly recommended.  While it's completely possible to install this code locally on any Linux systems, it requires manually satisfying pre-requisites, copying systemd unit files, registering the service, etc.  While I attempt to provide steps to perform this method of installation, I no longer test this install method regularly so users leveraging this method will be mostly left to their own to solve problems with versions and dependencies, although I will happily take updates to the documentation for these steps. 
 Please read the documentation for your preferred install method below for details on the require installation steps and configuration:

Note: This project supports only Linux platforms and will not run properly on Windows!

[Home Assistant Addon Install](https://github.com/tsightler/ring-mqtt/wiki/Installation-(Addon)) **<-- For users running Home Assistant OS or Home Assistant Supervised**

[Docker Install](https://github.com/tsightler/ring-mqtt/wiki/Installation-(Docker)) **<-- Fully supported and highly preferred**

[Manual Install](https://github.com/tsightler/ring-mqtt/wiki/Installation-(Manual)) **<-- Possible, but largely self-supported**

## Camera configuration
Please read the detailed [video streaming documentation](https://github.com/tsightler/ring-mqtt/wiki/Video-Streaming) for more information on configuring cameras for streaming of live and recorded events.

**!!!! Important note regarding camera support !!!!**    
The ring-mqtt project does not turn Ring cameras into 24x7/continuous streaming CCTV cameras.  Ring cameras are designed to work with Ring cloud servers for on-demand streaming based on detected events (motion/ding) or interactive viewing.  Even when using ring-mqtt, all streaming still goes through Ring cloud servers and is not local.  Attempting to leverage this project for continuous streaming is not a supported use case and attempts to do so will almost certainly end in disappointment, this includes use with NVR tools like Frigate, Zoneminder or others and there are significant functional side effects to doing so, most notably loss of motion/ding events while streaming (Ring cameras only send alerts when they are not actively streaming/recording).

## MQTT Topics
MQTT topics are built consistently during each startup.  The easiest way to determine the device topics is to run the script with debug output.  More details about the topic format for all devices is available in [Device MQTT Topics](https://github.com/tsightler/ring-mqtt/wiki/Device-MQTT-Topics).

## Supported Devices and Features
- Full support for 2FA including embedded web based authentication app (addon and standalone installs only, Docker includes a simple CLI)
- Supports the following devices and features:
  - Alarm Devices
    - Alarm Control Panel
      - Arm/Disarm actions
      - Arm/Disarm commands are monitored for success and retried automatically
      - Automatic and manual [sensor bypass](#sensor-bypass) when arming
      - Alarm states:
        - Disarmed
        - Armed Home
        - Armed Away
        - Arming (exit delay) 
        - Pending (entry delay)
        - Triggered
      - Disarm code support for Home Assistant (optional)
    - Base Station
      - [Volume Control](#volume-control) (only when using Ring primary account)
      - Panic Switches (same as panic sliders in Ring app, Ring Protect Plan is required)
      - Siren Switch
    - Keypad
      - [Volume Control](#volume-control)
      - Battery level
      - AC/Charging state
    - Ring Contact and Motion Sensors
    - Ring Flood/Freeze Sensor
    - Ring Smoke/CO Listener
    - First Alert Z-Wave Smoke/CO Detector
    - Ring Retro Kit Zones
    - Ring Range Extender
    - Ring External Siren
    - 3rd party Z-Wave door locks (Wi-Fi based locks integrated via Amazon Key are **NOT** supported as they use a completely different API)
    - 3rd party Z-Wave switches, dimmers, and fans
    - 3rd party Z-Wave motion/contact/tilt sensors (basic support)
    - 3rd party Z-Wave thermostats and temperature sensors
    - 3rd party Z-Wave sirens
    - Battery Level (for devices that support battery, detailed data in entity attributes)
    - Tamper Status (for devices that support tamper)
    - Device info sensor with detailed state information such as (exact info varies by device):
      - Communication status
      - Z-Wave Link Quality
      - Serial Number
      - Firmware status
      - Device volume
  - Ring Camera Devices
    - Motion Events
    - Doorbell (Ding) Events
    - Lights (for capable devices)
    - Siren (for capable device)
    - [Snapshots](#snapshot-options) (images refresh on motion events or scheduled refresh interval).
    - Live video streams via RTSP (streams start on-demand or can also be started via MQTT, for example to record based on events from other devices)
    - Recorded event streams via RTSP (playback of last 5 motion/ding recorded events selected via MQTT)
    - Battery Level (detailed battery data such as charging status and aux battery state in attributes)
    - Wireless Signal in dBm (Wireless network in attributes)
    - Device info sensor with detailed state information such as (exact info varies by device):
      - Wireless Signal
      - Wired Network Name
      - Firmware Status
      - Last Update Status
  - Ring Chimes (requires using Ring primary account)
    - Volume Control
    - Play ding/motion sounds
    - Enter/Exit Snooze Mode
    - Set Snooze Minute (must be set prior to entering snooze state)
    - Wireless Signal in dBm (Wireless network in attributes)
    - Device info sensor with detailed state information such as (exact info varies by device):
      - Wireless Signal
      - Wired Network Name
      - Firmware Status
      - Last Update Status
  - Smart Lighting
    - Lighting and motion sensor devices
    - Light groups (requires using Ring primary account)
    - Light duration (set per-device)
    - Device info sensor with detailed state information (exact info varies by device)
  - Location Modes
    - For locations without a Ring Alarm, can add a security panel style device for controlling camera settings via Ring Location Modes feature
    - Displays as an Alarm Panel in Home Assistant for setting modes and displaying mode state
    - Must be explicitly enabled using "enable_modes" config or ENABLEMODES environment variable
- Full Home Assistant MQTT discovery and device registry support - devices appear automatically
- Consistent topic creation based on location/device ID - easy to use with MQTT tools like Node-RED or other home automation platforms with MQTT support
- Support for multiple locations
- Monitors WebSocket connection to each alarm and sets reachability status if socket is unavailable (Home Assistant UI reports "unknown" status for unreachable devices), automatically resends device state when connection is established
- Monitors MQTT connection to trigger automatic resend of configuration and state data after restart/disconnect
- Monitors Home Assistant MQTT birth messages to trigger automatic resend of configuration and state data after Home Assistant restart
- Does not require MQTT retain and can work well with brokers that provide no persistent storage

## Debugging
Debug output is controlled using the **DEBUG** environment variable and leverages the terrific [debug](https://www.npmjs.com/package/debug) package.  To get debug output simply set the **DEBUG** environment variable as appropriate.  The debug message categories and the corresponding output are described below:

| Category | Description |
| --- | --- |
| ring-mqtt | Startup messages and MQTT topic/state messages only for simple text based entity topics |
| ring-attr | MQTT topic/state message for JSON attribute topics |
| ring-disc | Full MQTT Home Assistant discovery messages (for large environments can be quite wordy during startup) |
| ring-rtsp | Messages from RTSP streaming server the video stream on-demand scripts |

The default debug output for the Docker image, as well as the Home Assistant addon, is all categories (`DEBUG=ring-*`) but it is possible to override this by explicitly setting the **DEBUG** environment variable.  For the standard installation, debug output is disabled by default.  Multiple debug categories can be selected by combining them with a comma or by using wildcards.  Below are some examples:

**Debug messages from both simple topics and attributes topics**\
`DEBUG=ring-mqtt,ring-attr`

**Enable all ring-mqtt specific debug messages (this is the most useful for debugging issues)**\
This option can also be useful when using the script with external MQTT tools as it dumps all discovered sensors and their topics and allows you to monitor sensor states in real-time on the console.  
`DEBUG=ring-*`

**Debug messages from ring-mqtt and all sub-modules** (Warning, this extremely verbose and rarely needed!)\
`DEBUG=*`

**Example for Docker**
```bash
docker run -it --rm --mount type=bind,source=/etc/ring-mqtt,target=/data -e "DEBUG=ring-*" tsightler/ring-mqtt
```

**Example for Standard Install**\
`DEBUG=ring-mqtt ./ring-mqtt`

## Thanks
Many thanks to @dgreif and his excellent [ring-client-api API](https://github.com/dgreif/ring/) as well as his homebridge plugin, from which I've learned a lot.  Without his work it would have taken far more effort and time, probably more time than I had, to get this working.

Also, thanks to [acolytec3](https://community.home-assistant.io/u/acolytec3) on the Home Assistant community forums for the original Ring Alarm MQTT script.  Having an already functioning script with support for MQTT discovery saved me quite a bit of time in developing this script.
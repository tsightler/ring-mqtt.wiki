## Overview
The [ring-mqtt addon repository](https://github.com/tsightler/ring-mqtt-ha-addon) is a native Home Assistant addon. This project has nothing to do with HACS and attempts to add this repository to HACS will fail. The Home Assistant add-on store is only available when running Home Assistant Supervised installed via either Home Assistant OS or manually. If you are running Home Assistant Core via Docker or manual install into a Python virtual environment, there is no support for the addon store, however, you can still run the [ring-mqtt](https://github.com/tsightler/ring-mqtt) project directly to get the same capabilities.

**This add-on requires a working MQTT broker. Configuring Home Assistant MQTT support is outside of the scope of this document, but the standard Home Assistant Mosquitto MQTT broker add-on and MQTT integration is the recommended configuration.**

### Installation
1. Navigate to the add-on store in the Home Assistant UI (**Settings** -> **Add-ons** -> **Add-on Store**)
2. Select the three vertical dots in the upper right-hand corner and select **Repositories**
3. In the **Manage add-on repositories** screen enter the URL for this project's GitHub page (`https://github.com/tsightler/ring-mqtt-ha-addon`) and click **Add**
4. After adding the repository, scroll to find the addon or use the search field
5. Select the addon and click **Install**

### Set Configuration Options
Prior to starting the addon for the first time, review the configuration options by selecting the **Configuration** tab in the Home Assistant user interface. See [Global Configuration Options](https://github.com/tsightler/ring-mqtt/wiki/Configuration-Details#global-configuration-options) for details on available settings.

### Authentication
Two factor authentication (2FA) is mandatory and requires authentication to acquire a refresh token via the built-in web UI. The web UI will prompt for Ring account credentials and 2FA code and use this to acquire the initial token and authenticate to the Ring API, after which new tokens will be requested as needed and automatically saved in the state file.

To access this Web UI, start the add-on, click the **Open Web UI** button on the addon's **Info** page (via Home Assistant Ingress), and follow the prompts to perform the initial authentication.

### Device Level Options
Once ring-mqtt is running, review the [Device Level Options](https://github.com/tsightler/ring-mqtt/wiki/Configuration-Details#device-level-options) to customize individual behavior of cameras (including Video Mode), smart lighting, and various other features.

### Addon Specific Features
#### External RTSP Server Access
By default, the RTSP server included with this addon is exposed only for use within the Home Assistant environment. If desired, it is possible to allow external clients to connect to the RTSP server by exposing the RTSP port. To access this setting select the **Configuration** tab in the addon, scroll down to the **Network** settings, and select the port to expose the server on (default is 8554).

#### Branch Selection
The branch configuration option is designed to allow simple, temporary testing of the development branch of ring-mqtt directly from GitHub, without requiring the installation of a new image or addon version. This is primarily useful when troubleshooting an issue or when development has new device support that has not yet made its way to the main release channel. To use the development branch, simply set the "branch" configuration option to "dev". To return to the local code, revert the option value back to "addon" (or leave it blank).

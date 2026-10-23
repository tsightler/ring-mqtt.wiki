## Manual Install
Manual installation is possible, however, with the size this project has grown to, and the sheer number of variables across different Linux distributions, manual installation is considered unsupported. The project Dockerfile can be used as an additional reference, since it effectively is a scripted installation of ring-mqtt.

While manual installation is not particularly complex, it does require basic Linux administration knowledge such as working with systemd unit files, Go compilation, Node.js packages, and file/folder permissions. If this doesn't sound like you, using the fully tested and supported Docker image or Home Assistant Addon is highly recommended.

### Installation
#### Pre-requisites
- **NodeJS**: Version 20.16.0 or later (Node 22 LTS is recommended).
- **Go (Golang)**: Version 1.22 or later (required to compile the Go `ringstream` RTSP gateway helper).
- **Git**: Required to clone the repository.
- **MQTT Broker**: A running external MQTT broker (e.g. Mosquitto).

#### Perform Install
1. Clone the repository into a directory of your choice (the included systemd unit file assumes `/opt/ring-mqtt`):
```bash
git clone https://github.com/tsightler/ring-mqtt.git /opt/ring-mqtt
cd /opt/ring-mqtt
```

2. Make the startup script executable and install Node dependencies:
```bash
chmod +x ring-mqtt.js
npm install
```

3. Build the Go `ringstream` stream helper binary:
```bash
cd ringstream
go build -trimpath -ldflags "-s -w" -o ringstream .
chmod +x ringstream
cd ..
```

### Set Configuration Options
Prior to starting ring-mqtt, create a `config.json` file in the persistent data path (or current directory) with your MQTT broker information. See [Global Configuration Options](https://github.com/tsightler/ring-mqtt/wiki/Configuration-Details#global-configuration-options) for details on available settings.

### Authentication
Two factor authentication (2FA) is mandatory for accessing the Ring API. Using 2FA requires acquiring a refresh token using either the built-in web UI or the CLI tool:

#### Primary Method (Web UI)
If ring-mqtt is started without an existing refresh token, it will start a small web service at `http://<ip_of_server>:55123`. Navigate to this URL with your browser, enter your Ring account username/password and 2FA code, and the token will be automatically saved to `ring-state.json`.

#### Alternative Method (Command Line)
You can run the bundled CLI utility to acquire a token interactively before starting the service:
```bash
node ./init-ring-mqtt.js
```

**!!! Important Note regarding the security of your refresh token !!!**  
The refresh token provides complete access to your Ring account without requiring any additional account information, so be sure to protect your system from access by unauthorized parties.

### Device Level Options
Once ring-mqtt is running, review the [Device Level Options](https://github.com/tsightler/ring-mqtt/wiki/Configuration-Details#device-level-options) to customize individual behavior of cameras, smart lighting, and various other features.

### Starting ring-mqtt during boot
For standalone installs, the repo includes a sample systemd unit file located in `init/systemd/ring-mqtt.service`. It can be used to automatically start the script during system boot. Edit the file as required to match your chosen install path and user, copy it to `/lib/systemd/system/ring-mqtt.service`, and enable it:

```bash
sudo systemctl daemon-reload
sudo systemctl enable ring-mqtt
sudo systemctl start ring-mqtt
```

## Overview
For Docker installation, please read this document entirely as it covers important configuration steps that are required prior to running the Docker image.

All installation methods store configuration and state data in two separate files. The `config.json` file stores global configuration options needed for startup, while the `ring-state.json` file contains run-time generated state data such as the current refresh token, generated systemId, and device specific configuration options and generally should not be edited by hand. Because of this requirement, the Docker installation method **_requires_** a persistent volume from the host to be mapped to `/data` within the container.

**Note:** ring-mqtt requires access to an external MQTT broker (such as Mosquitto).

### Persistent Storage
Before the first run of the ring-mqtt image, select a source path on the Docker host to store the persistent data. The examples below use `<host_path>` which you can substitute with any valid path which Docker can access and to which it has read/write permissions. After creating the desired path continue with the steps below, substituting your source path for the `<host_path>` placeholder in the example commands below.

### Pull the Docker Image
While it is possible to build the image locally from the included Dockerfile, it is recommended to install and update by pulling the official multi-architecture image from the GitHub Container Registry (recommended) or Docker Hub. To pull the image manually without running the container, simply issue the following command:
```bash
docker pull ghcr.io/tsightler/ring-mqtt
```
*(Images are also available from Docker Hub at `tsightler/ring-mqtt`)*

### Set Configuration Options
Prior to running the container for the first time, you should create `<host_path>/config.json` with the appropriate information (specifically your MQTT broker settings). See [Global Configuration Options](https://github.com/tsightler/ring-mqtt/wiki/Configuration-Details#global-configuration-options) for details on the available settings.

A minimal `config.json` looks like:
```json
{
  "mqtt_url": "mqtt://<mqtt_broker_ip_or_hostname>:1883",
  "mqtt_user": "<username>",
  "mqtt_pass": "<password>"
}
```

### Authentication
Two factor authentication (2FA) is mandatory for Ring API access. Acquiring a refresh token can be done easily via the built-in Web UI or via the CLI tool:

#### Primary Method (Web UI)
When the container starts without an active refresh token, it automatically starts a lightweight web service on TCP port 55123. If you map this port when running the container (e.g. `-p 55123:55123`):
1. Open your web browser to `http://<docker_host_ip>:55123`.
2. Enter your Ring account email and password, then enter the 2FA code sent to your phone or authenticator app.
3. Upon successful authentication, the token is saved to `/data/ring-state.json` and ring-mqtt connects to Ring and begins normal operation. Subsequent token renewals happen automatically.

#### Alternative Method (Command Line)
If you prefer the command line, run the bundled `init-ring-mqtt.js` utility directly via Docker:
```bash
docker run -it --rm --mount type=bind,source=<host_path>,target=/data --entrypoint /app/ring-mqtt/init-ring-mqtt.js ghcr.io/tsightler/ring-mqtt
```
Follow the interactive prompts to enter your Ring credentials and 2FA code.

**!!! Important Note regarding the security of your refresh token !!!**  
The refresh token provides complete access to your Ring account without requiring any additional account information, so be sure to protect your system from access by unauthorized parties.

### Docker Run
To start the container with both RTSP streaming (port 8554) and the Web UI authenticator (port 55123) exposed:
```bash
docker run -d \
  --name ring-mqtt \
  --restart unless-stopped \
  -p 8554:8554 \
  -p 55123:55123 \
  --mount type=bind,source=<host_path>,target=/data \
  ghcr.io/tsightler/ring-mqtt
```

### Docker Compose
Docker Compose also works well if this method of managing Docker containers is preferred:
```yaml
version: "3.7"
services:
  ring-mqtt:
    container_name: ring-mqtt
    restart: unless-stopped
    image: ghcr.io/tsightler/ring-mqtt
    ports:
      - 8554:8554                      # RTSP port for media player access
      - 55123:55123                    # Web UI for Ring authentication
    volumes:
      - <host_path>:/data              # Persistent storage folder
    logging:
      options:
        max-size: 10m
        max-file: "3"
```

### Device Level Options
Once ring-mqtt is running, review the [Device Level Options](https://github.com/tsightler/ring-mqtt/wiki/Configuration-Details#device-level-options) to customize individual behavior of cameras (including Video Mode), smart lighting, and various other features.

### Docker Specific Features
#### External RTSP Server Access
When using camera support for video streaming, the container runs the embedded Go stream helper (`ringstream`) which serves RTSP on port 8554. If your media player or Home Assistant instance runs on another host or network, ensure TCP port 8554 is mapped (`-p 8554:8554`). If exposing this port publicly or across untrusted networks, it is HIGHLY recommended to configure an RTSP username and password in `config.json` (`livestream_user` and `livestream_pass`).

#### Branch Selection
The branch selection feature allows for easy, temporary testing of the latest development code from the development branch of ring-mqtt by pulling the latest code directly from GitHub, without requiring the installation of a new image. To use this feature, set the **BRANCH** environment variable:

- `BRANCH="latest"`: Fetches the latest code from the GitHub **main** branch prior to starting ring-mqtt.
- `BRANCH="dev"`: Fetches the latest code from the GitHub **dev** branch prior to starting ring-mqtt.

To revert to the local code included in the Docker image, simply remove the **BRANCH** environment variable.

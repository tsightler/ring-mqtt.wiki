## Manual Install
Manual installation is possible; however, this method is not regularly tested and you will mostly be on your own to solve any installation problems if you choose to use this method.  While manually installing ring-mqtt is not particularly complex, it does require basic Linux admin knowledge such as working with systemd unit files, installation of binary applications both using the system package manager and manually, as well as a working understanding of file/folder permissions, etc.  The fully tested and supported Docker image is highly preferred as it automatically satisfies all pre-requisites within the image.  If you decide to perform a manual installation, you will need to manually check for and update to any newly required pre-requisites when upgrading to new versions of ring-mqtt.

### Installation
#### Pre-requisites
- NodeJS version should be 16.14.0 or later (latest LTS version is recommended).  It's possible this code might run on 14.17.0 and later versions, however, no testing has been completed on versions older than the recommended version.
- [rtsp-simple-server](https://github.com/aler9/rtsp-simple-server) v0.18.2 or later should be installed and available in the system path.  You will need to download the appropriate binary for your architecture and place the file somewhere in the system path (/usr/local/bin is a common location). 
- The Mosquitto clients package (mosquitto_sub/mosquitto_pub) must be installed.  These clients should be available via the package manager on most distributions (Ubuntu/Debian: "sudo apt install mosquitto-clients")
- The jq package must be installed.  This package should be available via the OS package manager on most distributions (Ubuntu/Debian: "sudo apt install jq").

#### Perform Install
Once the pre-requisites have been met, simply clone this project from GitHub into a directory of your choice (the included systemd unit file below assumes /opt but can be easily modified):

```bash
git clone https://github.com/tsightler/ring-mqtt.git
```

Then switch to the ring-mqtt directory and run:

```bash
chmod +x ring-mqtt.js
npm install
```

This will install all of the required node dependencies.

### Set Configuration Options
Prior to running the container for the first time you should edit the <host_path>/config.json file with the appropriate information.  See [Global Configuration Options](https://github.com/tsightler/ring-mqtt/wiki/Configuration-Details#global-configuration-options) for details on the available settings.

### Authentication
Ring has made two factor authentication (2FA) mandatory thus the script now only supports this authentication method.  Using 2FA requires acquiring a refresh token using either the built-in web UI or the provided get-ring-token.js CLI tool.  Either method will prompt for account information and 2FA code, acquire the token and save it to the ring-state.json file.  From this point new tokens are updated automatically in the state file.  The two following methods are available for acquiring a token:

There are two primary ways to acquire this token:

#### Primary Method  
If the script is started and the ring_token config parameter is empty, it will start a small web service at http://<ip_of_server>:55123.  Simply navigate to this URL with your browser, enter your Ring account username/password and then 2FA code, and, if authentication is successful, the token will be saved and the script will connect to Ring and continue.

#### Alternative Method
Use the get-ring-token.js CLI utility which will prompt for your account information and 2FA code and the acquire the token and save it to the state file:

```bash
node ./init-ring-mqtt.js
```

**!!! Important Note regarding the security of your refresh token !!!**  
The refresh token provides complete access to your Ring account without requiring any additional account information so be sure to protect your system from access by unauthorized parties.

### Device Level Options
Once ring-mqtt is running review the [Device Level Options](https://github.com/tsightler/ring-mqtt/wiki/Configuration-Details#device-level-options) to customize individual behavior of cameras, smart lighting and various other features.

### Starting ring-mqtt during boot
For standalone installs the repo includes a sample systemd unit file, named ring-mqtt.service and located in the ring-mqtt/init/systemd folder, which can be used to automatically start the script during system boot.  The unit file assumes that the script is installed in /opt/ring-mqtt and it runs the script as the root user (to make sure it has permissions to write config.json), but you can easily modify this to any path and user you'd like.  Just edit the file as required and drop it in /lib/systemd/system then run the following:

```bash
systemctl daemon-reload
systemctl enable ring-mqtt
systemctl start ring-mqtt
```
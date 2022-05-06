## Overview
The 5.x release of ring-mqtt includes a number of configuration and operational changes that may require manual steps to return an upgraded setup to expected operational state.  These breaking changes are summarized below, please read carefully prior to performing the upgrade.

**Configuration Changes**
* The use of environment variables to configure Docker installs has been deprecated
* The MQTT connection is now defined via a single URL vs individual options for host/port/user/password.  This allows support for MQTTS and also additional advanced MQTT functions via the new MQTT options configuration.  See MQTT Options for details.
* The ring token is no longer a valid configuration option for any install method
* Camera support is now enabled by default and must be explicitly disabled by setting `enable_cameras: false`
* Snapshot mode is no longer a valid global configuration option and should be enabled individually for each camera.  See Snapshot Options for details.
* Beam duration is no longer a valid global configuration option and should be set for each light.  See Smart Lighting Options for details.

**Operational Changes**
* Arming bypass mode is no longer a global switch on the alarm, instead, individual contact/motion/zone sensors now include options to set the bypass mode on a per-sensor basis.  See "Bypass Options" for details.

The exact steps required to update your installation of ring-mqtt will vary based on the installation method used, please read the section below that matches your specific installation method (Addon/Docker/Standard).  

### Home Assistant Addon Install Configuration Upgrade
When upgrading the addon most users should not need to do anything, however, if your setup was not using automatic MQTT discovery and authentication, you will need to manually update the mqtt_url settings with the username/password/host as the legacy settings are not automatically migrated.  Also, when using any of the legacy global options such as snapshot settings or beam duration, you will need to enable those options on the individual devices instead.  See the standard documentation for details on how to configure these features in 5.x.

Also, after the upgrade the now unsused options may still appear in the Home Assistant UI, at the bottom of the configuration (below the "locations" configuration option).  These entries can be manually removed and the new configuration options saved.

### Docker Install Configuration Upgrade
Previous versions of ring-mqtt used environment variables for configuration when running in Docker.  With the release of 5.x this configuration method is deprecated.  Dockers installs now **require** a persistent volume to be mapped to the /data folder in the container (this was already highly recommended for storing the ring-state.json file).  On first run after upgrading to 5.x the existing environment variables will be used and a new config.json file will be written to the persistent volume.  For future startups settings will be read from the config.json file and environment variables will be ignored (the only exception is DEBUG environment variable).

If any of the legacy global options, such as snapshot settings or beam duration, were used previously, you will need to enable those options on the individual devices instead.  See the standard documentation for details on how to configure these features in 5.x.

### Standard Install Configuration Upgrade
When used with a standard install the configuration file will be read and automatically updated, removing legacy global options and using prior MQTT settings to generate the mqtt_url option.  This should happen automatically as long as ring-mqtt can write to the location with the config.json file (should be the case since previously this was how the ring token was updated on standard installs).  Also, standard installs will now use ring-state.json in the same manner as other installation methods
 
If any of the legacy global options, such as snapshot settings or beam duration, were used previously, you will need to enable those options on the individual devices instead.  See the standard documentation for details on how to configure these features in 5.x.





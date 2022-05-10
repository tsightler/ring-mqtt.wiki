# Upgrade Overview
The 5.x release of ring-mqtt includes a number of changes that will likely require manual steps to return an upgraded system to a fully operational state.  These changes are broken down below into [configuration](#configuration-changes) and [functional](#functional-changes) changes so please read each section carefully to understand the differences.

## Configuration Changes
The 5.x release of ring-mqtt uses the more flexible `mqtt_url` option to define the MQTT connection parameters vs separate options for MQTT host/port/user/password as in previous version.  This option uses a standard MQTT URL format `mqtt(s)://[username[:password]@]host[:port]` which allows the required connection information to be specified as a single option.  The port number is optional and, if not present, defaults to 1883 for non-encrypted connections (mqtt://) and 8883 for TLS encrypted connections (mqtts://).

There is also now an "mqtt_options" configuration parameter which accepts a comma separate list of advanced options that can be used for self-signed certificates, certificate based client authentication, or other advanced MQTT client options accepted by the MQTT.js library.  See MQTT Advanced Settings for more details.

The exact steps to adapt the configuration will vary based on the installation method.  Select the installation method below to review the specific steps:

[Home Assistant Addon Install](home-assistant-addon-install)

[Docker Install](docker-install)

[Manual Install](manual-install)

After making the required configuration changes review the [functional changes](functional-changes) section to learn more about important changes in behavior vs prior versions.

### Home Assistant Addon Install
Upgrading to ring-mqtt v5.x will revert to automatic MQTT service discovery with the default mqtt_url value of `mqtt://auto_username:auto_password@auto_hostname`.  If automatic settings were used previously, then simply remove the legacy MQTT settings and save the config file.  If manual MQTT settings were in use previously those settings will need to be migrated to the mqtt_url format manually prior to removing the MQTT legacy settings.  For example, if you previously had settings like this:

`mqtt_host: 192.168.1.180`
`mqtt_port: 11883`
`mqtt_user: mqtt_user`
`mqtt_password: myMqttAuth`

Then it will need to become the following:

`mqtt_url: mqtt://mqtt_user:myMqttAuth@192.168.1.180:11883`

Note that individual URL fields can be left at the default values to get automatic configuration for those specific fields.  For example, to use a manual username/password with TLS enabled MQTT on the default port with the built in Mosquitto addon the following configuration is valid:

`mqtt_url: mqtts://mqtt_user:myMqttAuth@auto_hostname`

With this URL the hostname and port will be automatically detected via the HA services API, but the username and password will use the manually configured values.

Once all manually configured legacy MQTT settings have been migrated to the MQTT URL format they should be deleted from the options list and saved.  Also, any remaining legacy configuration options such as snapshot_mode, beam_duration and ring_token should be removed from the configuration.

### Docker Install
Previously, Docker installation of ring-mqtt used environment variables for configuration, however, with the release of v5.x this configuration method is deprecated.  Docker installs now **require** a persistent volume to be mapped to the /data folder of the container (this was already highly recommended so will hopefully be common).  On the first run of the 5.x version the existing environment variables will be used and a new `config.json` file will be written to the containers /data directory.  During future startups this file will be read for all settings and any environment variables will be ignored (the DEBUG environment variable is the only exception to this).

While leaving these environment variables set will not cause any issues, it is recommended to remove the legacy environment settings after the creation of the `config.json` file.

### Manual Install
When used with a manual local installation the existing configuration file will be read during startup and automatically updated, converting legacy MQTT settings to the new mqtt_url option and removing any legacy global options.  This should happen automatically as long as ring-mqtt can write to the main ring-mqtt directory (this should already be the case as, in prior versions, this was how the ring token was stored for this install method).  Also, standard installs will now create and use a `ring-state.json` in the same manner as other installation methods, for storing the authentication token, persistent systemId, and device state information.
 
## Functional Changes
### Push Notifications
Prior versions of ring-mqtt used a polling method to detect ding and motion events every 2 seconds.  While this method was reliable, it was not as responsive as the push notification used for fast notifications in the Ring app and also was missing capabilities, such as the ability to get the UUID of the snapshot image included with those notifications.  Starting with v5.x push notifications are now used for this, however this does introduce some changes of behavior:

1) Previously, ding/motion events would be detected in ring-mqtt regardless of smart notification settings in the app.  However, with push notifications  






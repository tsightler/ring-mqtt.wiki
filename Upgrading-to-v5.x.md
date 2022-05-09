# Upgrade Overview
The 5.x release of ring-mqtt includes a number of changes that will likely require manual steps to return an upgraded system to a fully operational state.  These changes are broken down below into [configuration](#configuration-changes) and [functional](#functional-changes) changes so please read each section carefully to understand the differences.

## Configuration Changes
The 5.x release of ring-mqtt uses a new MQTT configuration method that leverages an MQTT URL to define the MQTT connection parameters vs the previously separate settings for host/port/user/password and uses the standard `mqtt(s)://[username[:password]@]host[:port]` URL format.  The port number is optional and, if left off, defaults to 1883 for non-encrypted connections (mqtt://) and 8883 for TLS encrypted connects (mqtts://).  The username and password information is also optional but authentication to MQTT.  There is also now an "mqtt_options" configuration parameter which accepts a comma separate list of advanced options that can be used for self-signed certificates, certificate based authentication, or other advanced MQTT client options accepted by the MQTTjs library.  See MQTT Advanced Settings for more details.

For details on configuration changes required review the section below that matches your specific installation method:

### Home Assistant Addon Installation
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

### Docker Installation
Previously, Docker installation of ring-mqtt used environment variables for configuration, however, with the release of v5.x this configuration method is deprecated.  Docker installs now **require** a persistent volume to be mapped to the /data folder in the container (this was already highly recommended and practically required previously for storing the ring-state.json file).  On the first run after upgrading to 5.x the existing environment variables will be used and a new config.json file will be written to the containers /data directory.  During future startups this file will be read for all settings and any environment variables will be ignored (the DEBUG environment variable is the only exception to this).

While leaving these environment variables set will not cause any issues, it is recommended to remove these settings and perhaps provide a note or comment that configuration change should be made to the config.json file.

### Standard Installation
When used with a standard, local installation the previous configuration file will be read during startup and automatically updated, removing legacy global options and using the prior MQTT option values to automatically generate the correct mqtt_url value.  This should happen automatically as long as ring-mqtt can write to the location with the config.json file (this should already be the case as, in prior versions, this was how the ring token was updated for the standard installation method).  Also, standard installs will now create and use a ring-state.json in the same manner as other installation methods, for storing the authentication token, persistent systemId, and device state information.
 
## Functional Changes
### Push Notifications






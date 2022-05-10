In addition to the `mqtt_url` option, which provides the information needed to connect to the MQTT broker, including full support for TLS encrypted connections, there is an additional advanced option `mqtt_options` that allows a comma separated list of options that will be passed to the MQTT.js client library during connection.  These options can be used for advanced scenarios such as self-signed certificates, client-based certificate authentication, and ignoring invalid certificates, some of the most popular options are:

| Option | Description |
|---|---|
| rejectUnauthorized | Set to 'false" to enable TLS connections to MQTT servers using self-signed certificates (default: true) |
| ca | Path to PEM encoded certificate file to override default trusted CA certificates (default: OS provided trusted CAs) |
| cert | Path to PEM encoded certificate chain file (default: none) |
| key | Path to PEM encoded private key file (default: none)|
| passphrase | String used to decode encrypted private key file (default: none) |
| clientId | String used to identify the client to the broker, mostly for logging purposes, default: `'mqttjs_' + Math.random().toString(16).substr(2, 8)` |

Other options should be possible but have not been widely tested.  To use these simply combine the required parameters into a comma separate list of options like the following example:

`--rejectUnauthorize=false, --ca=/path/to/ca.pem, --cert=/path/to/cert.pem, --key=/path/to/private.key, --passphase='my_private_key_password'`

This parameters will be read and parsed into a json options object.  Boolean string values will be converted to proper booleans, and file paths will be parsed and contents read into a buffer object as required prior to passing them to MQTT.js.
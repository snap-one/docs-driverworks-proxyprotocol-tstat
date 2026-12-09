## THERMOSTAT CONNECTION CLASSES

The Thermostat Proxy has up to three output connections. Only connection 1 is always present. Connections 2 and 3 are added when the proxy turns on [`has_outdoor_temperature`][1] or [`has_humidity`][2] and removed when it turns them off. These include:

1. Temperature (Class: `TEMPERATURE_VALUE`, always present) - Used to send temperature received from the proxy driver to other driver(s)
2. Outdoor Temperature (Class: `TEMPERATURE_VALUE`, only when `has_outdoor_temperature` is true) - Used to send outdoor temperature received from the proxy driver to other driver(s)
3. Humidity (Class: `HUMIDITY_VALUE`, only when `has_humidity` is true) - Used to send humidity received from the proxy driver to other driver(s)

[1]: https://snap-one.github.io/docs-driverworks-proxyprotocol-tstat/#thermostat-dynamic-notifications-has_outdoor_temperature
[2]: https://snap-one.github.io/docs-driverworks-proxyprotocol-tstat/#thermostat-dynamic-notifications-has_humidity

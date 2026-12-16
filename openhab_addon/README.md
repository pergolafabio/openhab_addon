# Home Assistant App: openHAB

An [openHAB](https://www.openhab.org/) (5.3.0.M7 / Java 21) app for Home Assistant, ready for openHAB 5.x bindings including **Home Assistant Bridge (`hassbridge`)**.

## Features

- Runs **openHAB 5.3.0.M7** on **Java 21** (Alpine Linux).
- Persistent configuration (`/config/conf`) and userdata (`/config/userdata`) mapped to Home Assistant `addon_config`.
- Automatic backup & userdata migration when upgrading openHAB versions.
- Configurable HTTP (`8080`) and HTTPS (`8443`) ports.
- USB, UART, and udev support for Z-Wave, Zigbee, and serial sticks.

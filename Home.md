Welcome to the homebridge-melcloud-control wiki!

### Plugin install
* `npm install -g homebridge-melcloud-control`

### Note
* The Heat Pump and Energy Recovery Ventilation v0.3.0 is in beta test.

### Important changes v0.1.x and above!!!
* The old plugin and config need to be first removed from Homebridge and HomeKit and added again.
* The platform name and password properties was changed due collision with same already exist plugins from other developers.

### Troubleshooting
* If for some reason the device is not displayed in HomeKit app try this procedure:
   * Go to `./homebridge/persist` macOS or `/var/lib/homebridge/persist` for RPI.
   * Remove `AccessoryInfo.xxx` file which contain Your device data: `{"displayName":"DeviceName"}`.
   * Next remove `IdentifierCashe.xxx` file with same name as `AccessoryInfo.xxx`.
   * Restart Homebridge and try add it to the HomeKit app again.
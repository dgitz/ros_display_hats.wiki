# Supported Displays:
 * Adafruit PiTFT Display Hats

# Configuration
 1. Perform necessary setup instructions per manufacturer.
 1. For PiTFT Displays perform the following:
     * Add startup rules to change device ownership flags:\
      `sudo chown <USER> /dev/fb0`\
      `sudo chown <USER>:<GROUP> /sys/class/backlight/soc:backlight/brightness`
     * Add device information to the Device Json file:
```json
 "DisplayHat1": {
 			"Parent": "<DEVICE NAME>",
 			"Type": "DisplayHat",
 			"Model": "PITFT_TOUCH",
 			"Capability": "Display",
                        "UseDefaultConfig": true           
 		}
```
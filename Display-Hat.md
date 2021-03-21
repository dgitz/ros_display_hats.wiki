# Supported Displays:
 * Adafruit PiTFT Display Hats

# Configuration
 1. Perform necessary setup instructions per manufacturer.
 1. For PiTFT Displays perform the following:
   1. Add startup rules to change device ownership flags:\
    `sudo chown <USER> /dev/fb0`\
    `sudo chown <USER>:<GROUP> /sys/class/backlight/soc:backlight/brightness`
   1. Add device information to the Device Json file:
 "DisplayHat1": {
 			"Parent": "DevModule1",
 			"Type": "DisplayHat",
 			"Model": "PITFT_TOUCH",
 			"Capability": "Display",
            "UseDefaultConfig": true           
 		}

# Supported Displays:
 * Adafruit PiTFT Display Hats

# Configuration
 1. Perform necessary setup instructions per manufacturer.
 1. For PiTFT Displays perform the following:
     * Add startup rules to change device ownership flags:\
`sudo chown robot /dev/fb0  # Set ownership on device fd` \
`sudo chown robot:robot /sys/class/backlight/soc:backlight/brightness # Set ownership on backlight fd` \
`echo "0" > /sys/class/backlight/soc\:backlight/brightness  # Disable backlight, to reduce power consumption.  Running the display node will enable the backlight as needed.`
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

# Testing
* Perform the following:
  1. Navigate to your catkin_ws workspace.
  1. Do: `cd devel/lib/ros_display_hats/`
  1. Run the test program: `./test_tfthatdriver`
  
# Supported Displays:
 * Adafruit PiTFT Display Hats

# Configuration
 1. Perform necessary setup instructions per manufacturer.
 1. For PiTFT Displays perform the following:
   - Add startup rules to change device ownership flags:\
    `sudo chown <USER> /dev/fb0`\
    `sudo chown <USER>:<GROUP> /sys/class/backlight/soc:backlight/brightness`

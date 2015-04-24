# Installing the operating system
I installed a raspbian pre-configured for the Capacitive touchscreen with an image downloaded from this page: [https://learn.adafruit.com/adafruit-2-8-pitft-capacitive-touch/easy-install](https://learn.adafruit.com/adafruit-2-8-pitft-capacitive-touch/easy-install). Since the installation instructions differ per operating system and  provided on [this page](http://elinux.org/RPi_Easy_SD_Card_Setup) are quite good, you can follow these.

# Configuring the Raspberry Pi
You can configure some settings on your Raspberry Pi using the command
    sudo raspi-config
Here you can easily do some configurations. Some that I preferred to do:
* Expand the file-system (1) - The initial installation of the OS does not make full use of your SD card. Why throw away so much space?. This option makes sure you use your whole SD card.
* Internationalization options (4) - Configure your timezone and locale settings
* Advanced options (8) - Host name (A2) - Of course you want your Pi-Jukebox recognizable in the network as such, so change it to 'pi-jukebox'. This step is not a necessity for following steps.

# Installing mpd and mpc
    sudo apt-get install mpd mpc

# Setting up the NAS drive connection
For mpd 
# Setting up USB stick configuration
Because I wanted to make sure I was able to access the USB stick, whatever name it might have, I 

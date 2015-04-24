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
At first we'll just install mpd. In a later section I'll cover the configuration of mpd. To install mpd and the command line client mpc execute:
    sudo apt-get install mpd mpc

# Music library
## Setting up the NAS drive
My NAS drive contains a publicly (LAN public) available directory called Public, which in turn contains my music folder surprisingly called 'Music'. 
### Mounting the NAS
For mpd to be able to make use of your NAS drive you need to mount it at boot time. First create a directory where the NAS drive will be mounted:

    sudo mkdir /mnt/nas_drive

Then, to make sure the drive mounts on boot, edit fstab:

    sudo nano /etc/fstab

and add something along the following line

    //_your.nas.drive.ip_/Public /mnt/nas_drive cifs guest,uid=1000,gid=1000,iocharset=utf8 0 0

Now everything should be ready to mount the NAS at boot. To mount without rebooting now (and test whether it works), do:

   sudo mount -a

Hopefully you didn't get an error message. See if the NAS content is available on your Pi-Jukebox, do:

    ls -l /mnt/nas_drive

Does the output look familiar? Then everything should be fine

###Making the NAS available for mpd
In order for mpd to be able to scan the music on the NAS we must make a link to the NAS drive in the directory where mpd scans it's music. Keep in mind that I stored my music in a subdirectory called 'Music' of the just mounted directory 'Public'. Make the link like so:

    sudo ln -s /mnt/nas_drive/Music/  /var/lib/mpd/music/

## Setting up USB stick configuration
Because I wanted to make sure I was able to access the USB stick, whatever name it might have, I made use of usbmount. This utility mounts all usb drives in the directory /media in subdirectories called usb0,usb1 and so on.

    sudo apt-get install usbmount

To make the mounted USB sticks available to a mpd scan we also make a link to these:

    sudo ln -s /media/ /var/lib/mpd/music/
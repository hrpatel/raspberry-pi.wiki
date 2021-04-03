# Summary
Notes and resources collected while setting up `sol`

# Resources

Ubuntu 20.04 LTS
* USB only
  * https://www.raspberrypi.org/forums/viewtopic.php?f=131&t=278791
  * https://jamesachambers.com/raspberry-pi-4-ubuntu-20-04-usb-mass-storage-boot-guide/ (more info)
* MicroSD/USB boot:
  * https://askubuntu.com/questions/1254810/booting-ubuntu-server-20-04-on-pi-4-from-usb.
  * TLDR: Rename (from `writable`) or remove the 2nd partition on MicroSD card so the one on the USB drive is used during boot. **WARNING: Remove/rename the `LABEL=system-boot` partition from the SSD so `/boot` is mounted from the MicroSD**
    * Once the SSD boot partition is renamed/removed, see `WTF missing linux modules` on https://github.com/hrpatel/raspberry-pi/wiki/k3s-Installation to fix the modules permanently

# Procedure
* Set hostname
* Fix linux modules [optional] (if you forgot to remove boot partition like I did)
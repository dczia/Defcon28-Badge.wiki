Welcome to the Defcon28-Badge wiki!


# Notes

Build Image

* Enable SSH on /boot partition
* Turn off auto file expand
  * https://raspberrypi.stackexchange.com/questions/56621/temporarily-disable-expand-filesystem-during-first-boot
* make fs a wee bit bigger ~ 3.2G
  * https://raspberrypi.stackexchange.com/questions/499/how-can-i-resize-my-root-partition
* install git
* clone repo
* build stuff
* re enable auto file expand
* image 
  * dd if=/dev/sdb of=foo.img bs=512 count=7666778 <-- Count needs to be end sector of 2nd partition
  * https://raspberrypi.stackexchange.com/questions/47325/copy-multiple-partitions-to-one-img-file
  

SOFTWARE IMAGES

These images are covered by the same license as the code contained in this
repository.

Model 50:  
https://github.com/bobbybudnick/SFS-Mobile-Internet-Device/tree/R28-Mission  
Model 51:  
https://github.com/bobbybudnick/SFS-Mobile-Internet-Device/tree/R29-Continuance  
(most any x86 device/all models of Lattepanda supported more or less)  
no installer recovery ISO available  
copy the files from the repository into /home/pi/MID_SOURCE  
run the make mid script and cross your fingers  
apt-get a distro upgrade for newer kernels  
install kernel upgrade for pcg02 pro intel gpu  
configure hibernation  
easystroke setup  
comment ethernet lines in interfaces

Model 38 (VIM3) (Deprecated):  
https://github.com/bobbybudnick/SFS-Mobile-Internet-Device/releases/tag/R23-Infinity-Image  
https://github.com/bobbybudnick/SFS-Mobile-Internet-Device/tree/R25-Balance  
build hardware to model 38 specifications  
flash iso with usb burning tool - customized for 1280x720 resolution  
copy repository files to installed system  
expand easystroke source code folder  
run SETUP_PHASE_1 and 2  
run main thread with usb keyboard attached for testing  
if everything works set main thread to autostart

Model 28/29/31/32 (VIM3) (Deprecated):  
https://github.com/bobbybudnick/SFS-Mobile-Internet-Device/releases/tag/R23-Infinity-Image  
https://github.com/bobbybudnick/SFS-Mobile-Internet-Device/releases/tag/R23-Infinity-Code  

Model 16/21/23 (Lattepanda (original)/5" capacitive screen) (Deprecated):  
https://github.com/bobbybudnick/SFS-Mobile-Internet-Device/releases/tag/R21-Fastlane-Image  
build hardware to model 16/21/23 specifications  
write model 16/21/23 installer/recovery iso  
install devuan with user "pi" from installer/recovery iso  
mount custom files third partition on installer/recovery iso  
run SETUP_PHASE_1 from custom files partition  
reboot  
log out  
mount custom files partition on installer/recovery iso  
run SETUP_PHASE_2 from custom files partition  
reboot or logout/login  
run main thread with usb keyboard attached for testing  
if everything works set main thread to autostart

Model 17 (Odroid c0/5" capacitive screen) (Deprecated):  
https://github.com/bobbybudnick/SFS-Mobile-Internet-Device/releases/tag/R20-Resurrection-Image  
build hardware to model 17 specifications  
run main thread with usb keyboard attached for testing  
if everything works set main thread to autostart

Model 14/15 (Odroid C0/5" resistive or capacitive screen) (Deprecated):  
https://github.com/bobbybudnick/SFS-Mobile-Internet-Device/releases/tag/R18-Newwave-Image

Model Zero (Pi Zero/4" 480x320 SPI Screen) (Deprecated):  
https://github.com/bobbybudnick/SFS-Mobile-Internet-Device/releases/tag/R15-Zero

Model 9 (Pi 3/5" HDMI Screen) (Deprecated):  
Image: https://github.com/bobbybudnick/SFS-Mobile-Internet-Device/releases/tag/R17-Nextgen-Image  
Extra: https://github.com/bobbybudnick/SFS-Mobile-Internet-Device/releases/tag/R16-Extra

Model 7/8 (Pi 3/4" HDMI Screen) (Deprecated):  
https://github.com/bobbybudnick/SFS-Mobile-Internet-Device/releases/tag/R14-Small

Model 1/2/3/5/6/ (Pi 2/5" or 4" HDMI screen) (Deprecated):  
https://github.com/bobbybudnick/SFS-Mobile-Internet-Device/releases/tag/R7-Small

Model 4 (Pi 2/7" 1280x720 HDMI screen) (Deprecated):  
https://github.com/bobbybudnick/SFS-Mobile-Internet-Device/releases/tag/R1-Large

Further Reading:  
[Assembly Howto](https://github.com/bobbybudnick/SFS-Mobile-Internet-Device/wiki/Assembly-Howto)  
[FAQ](https://github.com/bobbybudnick/SFS-Mobile-Internet-Device/wiki/F.A.Q.)  
[Quirks](https://github.com/bobbybudnick/SFS-Mobile-Internet-Device/issues)


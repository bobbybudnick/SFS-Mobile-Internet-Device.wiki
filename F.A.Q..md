**This is just some crap you have taped together.  You can't license this can you?**  
Commercial computers are just some crap somebody has soldered together. This project is represenative of significant design time put it into making a series of working and practical pocketable devices.  This has tangible value so I am asking to be credited through an open source hardware and software attribution license.  The specific licenses are referenced on the software
release page and the hardware designs page.

**How did you get into doing this?**  
I have been working on this project for a year but thinking about it for about 3 years now.  I have a background in Android and Windows Mobile and followed some of the first smartphones and PDAs in the 90s.

**Other smartphones are way better so why bother doing this?**  
I'm not so sure they are.  I don't like the simplified interfaces of current smartphones along with the security issues and heavy focus on social media.  Anyway you already have your super smartphone so why criticize this project?

**What modifications were made to KDE?**  
remove unnecessary services leaving only timezone/input actions/power management  
set low display resolution and low cpu  
add plasma keyboard to panel and increase size  
setup gestures  
add script autostart  
increase window button size  
increase scrollbar size  
remove unnecessary tray icons  
activate auto login  
remove unnecessary services in /usr/share/autostart  
force phone and messaging window to fixed size  
setup kmenu with web mode/terminal/qupzilla/messaging/email/phone/sms/chromium/router

**What modifications were made to Devuan?**  
copy scripts     
copy config.txt to /boot/config.txt  
edit /etc/shadow to remove root password  
bootup then fdisk expand partition from original and resize2fs expand filesystem  
kde-standard build-essential xinput linphone alsa-utils kdesudo usb-modeswitch libxtst-dev automake libx11-dev xinput-calibrator wvdial xdotool kuser qupzilla psmisc  
add user  
visudo: pi     ALL=(ALL) NOPASSWD: ALL - must be at very end  
create /etc/modules-load.d/snd-bcm2835.conf with snd-bcm2835 - start audio  
edit /etc/network/interfaces and comment out references to eth0 - stop boot hang  
add user to all groups

**Screen resolution and size is poor for desktop use.  How can you do any work?**  
At the existing resolution you can force window sizes in KDE and adjust browser zoom in qupzilla.  You can even boost the "virtual" framebuffer resolution to practically any you would like at the result of increased blurriness.  Something like 960x540 is a good trade-off.

**Why not use MicroUSB like everything else?**  
The Pi and all these additional USB devices are not very efficient.  There are also not many off the shelf MicroUSB power output boards that support charging while the device is actually running.  One such example, Adafruit Powerboost 1000C is unreliable when run with such a large load.  Another option is to use separate power and charging boards but investigation has revealed that it takes up too much additional space.

**What are the best tools to use for this?**  
A large clean metal-free workspace to prevent frustration and shorts.  A digital soldering iron with lead solder, flux, sandpaper and 90% alcohol for making strong solder connections to batteries.  A dremel tool to grind down your USB connector housings for more thinness.  Good scissors for your tape, a wire stripper, spare colored wire, your sticky mounting tape and kapton as mentioned before ,electrical tape and tweezers or needlenose pliers for getting to your micro sd cards.

**What compression do you use for the images?**  
This will be needed if you want to upload your own modified images to github.  This specific command is able to compress the 8GB images down to less than 2GB to fit within the github binary file limit.  Within KDE itself, 7zip was the closest and fast also.  
xz -9ezkvv nameofimage.img  
Filter: --lzma2=dict=64MiB,lc=3,lp=0,pb=2,mode=normal,nice=273,mf=bt4,depth=512

**The included Chromium gives SSL errors.  What can I do to fix?**  
You can start it with --ignore-certificate-errors until we can do something about the real time clock.  It was just included for HTML5 support anyway.

**Linphone freezes up while making or receiving a call.  What's going on?**  
Make sure the dreaded Pulseaudio has not been accidentally chosen in your Linphone multimedia settings.

**How to control the screen backlight by software?**  
You could use a mosfet to do this by tapping into the screen power switch. But this is ultimately pointless for several reasons:  
loss of reliablity due to increased complexity  
extra work during the build  
complicates the build due to less space  
less space to add additional components          
switch is already there so it is recreating the wheel  
screen only uses ~150ma

**What is the power usage and battery life?**  
.55A idle with no accessories screen on  
.40A idle with no accessories screen off  
.50A idle with keyboard screen on ethernet off  
.35A idle with keyboard screen off ethernet off  
.55A idle with keyboard/e303 without sim screen on ethernet off  
.60A idle with keyboard/e303 with sim screen on ethernet off  
.65A idle with keyboard/e303 with sim screen on ethernet off data on ping off  
.75-.85A idle with keyboard/e303 with sim screen on ethernet off data on ping on  
.87A idle with keyboard/313 with sim screen on ethernet off data on ping on  
.62-.77A idle with keyboard/340 with sim screen on ethernet off data on ping on  
600ma usage possible while data transfering with screen off minus amp/bt/kb  
maybe as much as 12 hours life possible with 8000mah  
usage of keyboard - less than .01a - less than 10ma  
usage of canakit wireless keyboard - .03a - 30ma  
real world usage of 5" 313 device - 1.4A  
real world usage of 5" 340 device - 0.9A

**How does Linux cellular data work?**  
cellular dial up modem - dialup utility handles dhcp through ppp0  
(any traditional dialup utility) - huawei e303  
/////  
cellular direct ip modem - dhclient for dhcp through wwan0  
AT command based connection - sierra 313 needs jumpstart with APN on /dev/ttyUSB3  
QMI based connection  
MBIM based connection - sierra 340u

**What about dedicated 3G/4G chips?**  
The only available 3G/4G "breakouts", which are chips with all required components on a board, are the Adafruit Fona boards which have limited data capability of about 4Mbps which is the speed of their onboard serial port.

**Thunar seems broken and will not copy files to a samba server?**  
Thunar does not handle strange file names well.  Try to make the filename more normal looking with no spaces.  This is in contrast with Konqueror which always transfers files properly.

**What changes were made to XFCE?**  
PRE BOOT:  
libgcrypt from chromium release to home folder  
XVkbd configuration  
MAIN_THREAD_GTK script  
ON_SCREEN_KEYBOARD script  
WEB_BROWSER script  
LOCKER_GTK script  
Pupi high DPI theme  
XFCE .local/share configuration  
XFCE .config configuration  
easystroke source  
easystroke configuration folder  
new gestures tutorial image  
devilspie configuration folder  
Pupi themerc  
.dmrc  
Main Thread.desktop   
POST BOOT:  
easystroke install without parallelization  
g++ libboost-serialization-dev libxtst-dev libdbus-glib-1-dev intltool xserver-xorg-dev  
libgtkmm-2.4-dev  
xfce4 devilspie xfce4-terminal pidgin gvfs-backends zenity


**This is just some crap you have taped together.  You can't license this can you?**  
Commercial computers are just some crap somebody has soldered together. This project is represenative of significant design time put it into making a series of working and practical pocketable devices.  This has tangible value so I am asking to be credited through an open source hardware and software attribution license.  The specific licenses are referenced on the software
release page and the hardware designs page.

**Other smartphones are way better so why bother doing this?**  
I'm not so sure they are.  I don't like the simplified interfaces of current smartphones along with the security issues and heavy focus on social media.  Anyway you already have your super smartphone so why criticize this project?

**What modifications were made to KDE?**  
remove unnecessary services leaving only timezone/input actions/power management  
set low display resolution and low cpu  
add xvkbd to panel  
add script autostart  
increase window button size  
increase scrollbar size  
remove unnecessary tray icons  
activate auto login  
remove unnecessary services in /usr/share/autostart  
force phone window to fixed size  
setup kmenu

**What modifications were made to Devuan (image mastering steps)?**  
delete /boot directory and replace with ads7846 compatible /boot directory  
delete old modules in /lib/modules and replace with matching modules  
/////  
edit config.txt  
copy install script  
/////  
fdisk  
resize2fs  
install software  
/////  
deconfigure ethernet  
copy scripts  
copy support files-LOCK_STATUS(gtk)/MOVE_NOTIFICATION(gtk)/FIRST_BOOT  
copy folders  
copy applications (desktop files) to .local/share/  
copy devilspie to .devilspie - gtk  
copy easystroke to .easystroke  
copy pupi to /usr/share/themes - gtk  
copy themerc /usr/share/themes/Pupi/xfwm4 - gtk  
/////  
add user with custom script  
edit sudoers file with pi ALL=(ALL) NOPASSWD: ALL and uncomment allow any  
change shell to bash  
change password to raspberry  
compile hub-ctrl  
compile and install easystroke  
login to generate config and manually configure if not fully replacing config  
copy kde (plasma-desktop-appletsrc/kwinrulesrc/kickoffrc) to .kde - kde  
copy config to .config - gtk  
install display manager - gtk  
setup auto login with display manager  
set main thread to automatically start on login  
disable root account with sudo passwd -l root

**Screen resolution and size is poor for desktop use.  How can you do any work?**  
At the existing resolution you can force window sizes in KDE and adjust browser zoom in qupzilla.  You can even boost the "virtual" framebuffer resolution to practically any you would like at the result of increased blurriness.  Something like 960x540 is a good trade-off.

**Why not use MicroUSB like everything else?**  
The Pi and all these additional USB devices are not very efficient.  There are also not many off the shelf MicroUSB power output boards that support charging while the device is actually running.  One such example, Adafruit Powerboost 1000C is unreliable when run with such a large load.  Another option is to use separate power and charging boards but investigation has revealed that it takes up too much additional space.

**What compression do you use for the images?**  
This will be needed if you want to upload your own modified images to github.  This specific command is able to compress the 8GB images down to less than 2GB to fit within the github binary file limit.  Within KDE itself, 7zip was the closest and fast also.  
xz -9ezkvv nameofimage.img  
Filter: --lzma2=dict=64MiB,lc=3,lp=0,pb=2,mode=normal,nice=273,mf=bt4,depth=512  
This will twin turbocharge your compression by zeroing out free space:  
dd if=/dev/zero of=/crap bs=20971520  
rm /crap  
now dd the image  
now compress the image

**How to control the screen backlight by software?**  
You could use a mosfet to do this by tapping into the screen power switch. But this is ultimately pointless for several reasons:  
loss of reliablity due to increased complexity  
complicates the build due to less space   
switch is already there so it is recreating the wheel  
screen only uses ~150ma

**What about dedicated 3G/4G chips?**  
The only available 3G/4G "breakouts", which are chips with all required components on a board, are the Adafruit Fona boards which have limited data capability of about 4Mbps which is the speed of their onboard serial port.

**What are some good anonymous file hosting providers?**  
ufile.io - 30 days  
jeodrive.com - 40 days  
gofile.io - unlimited

**How to upload stuff to github without the web interface?**  
copy files to folder  
switch to folder  
git init SFS-Interstellar  
git remote add origin https://github.com/bobbybudnick/SFS-Interstellar.git  
git add --all  
git commit -m "initial commit"  
git pull origin master --allow-unrelated-histories  
git push origin master

**What further optimizations were done to enable KDE 4 on the Pi Zero?**  
disable akonadi  
use claws-mail instead of thunderbird  
edit main thread to not start kopete  
remove all applications from /usr/share/autostart except for plasma  
turn every option off in kwin settings

**What changes were made to snes9x included with the Pi Zero images?**  
https://github.com/otty/snes9x-raspi  
aoss ./snes9x -sh -f 3 -nt -nw -ne -r 1 -sy ~/NAMEOFROM  
does segfault though but works anyway  
needs alsa-oss  
-lm to LDLIBS in makefile  
-mfloat-abi=hard to soft or softfp to OPTIMIZATION in makefile  
does not seem to require raspberry pi development libraries  

**How to do advanced configuration of Claws Mail?**  
Claws mail has an easy setup but a few things can be done to improve it for touchscreen use.  
*Load notification plugin/Set tray icon on/set include inbox only/set minimize on close  
*Set the toolbar to icons only to reveal the delete mail icon

**What tricks do smartphone manufacturers use to save battery life?**  
One trick is to switch to using wifi instead of cellular because a wifi radio can use 10x less power.  I prefer not to use wifi at all so will not be using this approach.  Another trick is to put the phone CPU into a special sleep mode that wakes up when signaled by an incoming call from the baseband processor.  This is not possible to do with a USB cellular device because it requires the host CPU to be running at all times.  This means that, for the same size and type of device, our battery must be larger.  If an Iphone running data all day lasts 12 hours then our device at 1.2A will need over a 12000mah battery which is quite impractical.  The only solution is to keep a charger close or optimize for power.

**I am using Debian without systemd and modemmanager needs polkit to work
and polkit needs modemmanager and/or I get an error like "policykit
authorization failed..." when running mmcli.  How can I fix this?**  
Install the build dependencies for modemmanager with sudo apt-get build-dep modemmanager.  Install the modemmanager source with sudo apt-get source modemmanager.  Change the line for polkit in the rules file to with --with-polkit=no.  Did you think you were finished?  Now edit modemmanager.install and remove the polkit line to prevent errors during the compile.  Now compile with dpkg-buildpackage -us -uc.  Now only the modemmanager package needs to be reinstalled.

**I am using Debian with systemd.  How can I remove it quickly?**  
apt-get install sysvinit-core sysvinit-utils  
cp /usr/share/sysvinit/inittab /etc/inittab  
reboot  
apt-get remove --purge --auto-remove systemd

**What is the deal with alsa configuration?**  
Like a virus, /var/lib/alsa/asound.state can be almost impossible to reset.  The only way is to stop alsa, remove the file as root and then immediately emergency sync and reboot.  Any settings read from any user's .asoundrc are put into this file.  .asoundrc is usually read immediately.  Though, sometimes speaker-test or a sound needs to be played to reset the configuration.

**How to setup repeater mode with a dd-wrt router?**  
set wan ip as appropriate for router as client  
set lan ip network different than wan ip network  
add bridged virtual interface with desired repeater ssid  
set wireless mode to repeater  
specify ssid and security for router as client  
may need to set basic rate in advanced wireless settings  
may need to disable telnet and wan counter  
may need to setup scheduled reboot if all else fails???

**What is the way forward in terms of software support?**  
For now Debian Jessie and Jessie-based distributions are best because they include KDE 4 by default.  Ubuntu has dropped KDE 4.  We have to hope for a KDE 4 preservation effort or more small SBCs with more RAM.

**How is kickoff (application launcher) setup by default?**  
Kickoff configuration includes ~/.kde/share/config/kickoffrc and .local/share/applications.  
The following are the list of default applications.  
qupzilla  
terminal  
silence/clamor  
extremetuxracer  
wolf4sdl  
numpty physics  
ltris  
pinball

**Why does Linphone not respect silence mode and/or volume controls?**  
Linphone appears to drive the audio device directly without respect to the mixer when the device is specifically chosen.  Choosing the default device causes Linphone to defer to the mixer.  This also means Linphone can have
different call behavior depending on the chosen audio device.  Ideally, only the ringer should be set to the default device to allow the user to still make and take phone calls while in silence mode.

**How to configure CUPS to print working color from an HP laser printer?**  
Set the printer up as a "Generic PostScript Printer".

**How to do USB tethering (internet connection sharing) without running into power/stability trouble?**  
On Odroid C0 devices having many USB devices connected overloads the onboard 5V regulator.  You can use a powered USB hub as one option.  Another option is to disconnect the touchscreen power and use an external power adapter to reduce the load on the device itself.  You will lose the touchscreen but you can just attach a USB keyboard/mouse to your USB hub along with your USB ethernet adapter.  Then you simply run the custom ROUTER application.
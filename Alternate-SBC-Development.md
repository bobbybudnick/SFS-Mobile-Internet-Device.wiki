Phase 1
-----

Hardware revisions of the Raspberry Pi have stagnated compared to competitors.  In addition, there were a number of additional problems related to the interaction between the Pi and accessories:

failures include:  
mystery linux restarts  
mystery xorg restarts  
cellular device Huawei 308 overheating/power draw/unreliability  
cellular device Huawei 303 unreliability  
SPI touch failure  
poor battery life  
overheating with Pi 3

-----

A number of competitors were evaluated:

Libre Board AML-S905X-CC (tested)  
no debian jessie images available  
no vesa resolution support for 800x480

wand pi (upcoming)  
previous boards supported freebsd

nano pi 2 - out of production  

nano pi s2 - in production/china post shipping

The Odroid series of SBC boards were chosen based on many factors as will hopefully be evidenced in the notes here.

-----

What tricks do smartphone manufacturers use to save battery life?  
One trick is to switch to using wifi instead of cellular because a wifi radio can use 10x less power. I prefer not to use wifi at all so will not be using this approach. Another trick is to put the phone CPU into a special sleep mode that wakes up when signaled by an incoming call from the baseband processor. This is not possible to do with a USB cellular device because it requires the host CPU to be running at all times. This means that, for the same size and type of device, our battery must be larger. If an Iphone running data all day lasts 12 hours then our device at 1.2A will need over a 12000mah battery which is quite impractical. The only solution is to keep a charger close or optimize for power.

-----

Odroid general tips

7z fails with ark creating corrupt 192mb images  
use xz on file directly instead

screen rotation - old method - no acceleration  
Modified /etc/X11/xorg.conf file.  
In Section "Device"...  
Replac: Driver "armsoc" with Driver "fbdev"  
Comment out: Option "fbdev" "/dev/fb0"  
and add: Option "Rotate" "CW"

screen rotation - new method - acceleration  
Section "Device"  
Identifier "Mali FBDEV"  
Driver "fbturbo"  
Option "fbdev" "/dev/fb0"  
Option "Rotate" "CCW"  
Option "SwapbuffersWait" "true"  
EndSection

2 ADC input ports on the 40-pin header:  
ADC.AIN0 : Pin #40  
ADC.AIN1 : Pin #37  
Access the ADC inputs via sysfs nodes:  
/sys/class/saradc/ch0  
/sys/class/saradc/ch1  
1.8 volt max with 0-1023 steps

adafruit max98357 > odroid i2s  
LRC > I2S_LRCLK  
BCLK > I2S_SCLK  
DIN > I2S_DATA_OUTPUT

-----

Odroid C0 tips

power usage is near zero after shutdown  
compare to pi which uses 200ma or more after shutdown

removing odroid_hdmi driver in boot.ini does not work  
so .asoundrc must make the i2s device the primary device

large software support with odroid c1 images  
could be used for thinnest possible 5" design  
unsoldered USB for more flexibility  
battery connector with 2a charging  
onboard adc tied into battery connector  
built in power switch  
full size hdmi so no adapters needed  
smaller than pi 2/3  
no ethernet to save power  
i2s for audio  
one USB for hub with mic/cellular/open port  
one USB for screen

GTK_FIX - red herring - see below  
some gtk applications on kde have black screen elements  
modemmanager:  
.config/gtk-3.0/settings.ini with gtk3-engines-oxygen  
fixes some screen elements  
this also allows it to obey (some) kde color rules  
other gtk applications:  
.gtkrc-2.0 with gtk2-engines-oxygen  
fixes some screen elements  
these obey (some) kde color rules by default  
(better workaround may be to set color to 16 bit instead of 32 bit)

dynamic hdmi control without cec  
hdmi can be controlled with xset provided boot.ini is setup  
toggle the monitor_onoff setting for hdmi phy

7" waveshare capacitive screen interaction  
screen flickers on external power  
screen flickers on battery power  
may not affect stability because of dedicated bus  
maybe bad soldering or maybe weak bus voltage

charger quality  
charger input is very sensitive  
appears to switch to using 5v source instead of battery  
cannot use usb extension cables  
may need to use ac extension to get close enough

software rendering  
with fbdev certain 3d features will not work because they are not exposed by driver  
installing libgl1-mesa-swx11 works around the problem

build remarks  
bad dupont cable caused i2s failure  
Sandisk U3 A1 Pixtor 32GB gold noticeably faster than basic Sandisk 8GB ultra  
model 15 shows noticeable cellular signal increase

-----

Odroid C2 tips

armbian-next hdmi fails with waveshare devices  
this configuration was not enough to work  
setenv display_autodetect "false"  
setenv m "800x480p60hz"  
setenv vout "dvi"

touchscreen resolution support  
older images must uncomment 800x480 mode in boot.ini  
newer images have setenv display_autodetect "true"

touchscreen electrical support  
screen causes a USB power surge which shuts down ports  
on odroid power this happens - display does not work  
on external or y power this happens also - display works  
the way to fix is to prevent power draw from odroid USB  
connect external power connector to power supply  
connect touch connector to green and white wires only  
the screen and odroid may need to share a common ground

usb otg  
can be used as 5th usb port  
for keyboard with usb audio/microphone/screen/cellular

-----

Power usage figures

C2 power audit with 5 inch screen (amps)  
.90 light on with keyboard  
.85 light on without keyboard  
.68 light off without keyboard  
.72 light on with keyboard no jumper  
.67 light on without keyboard no jumper  
.51 light off without keyboard no jumper  
.74 light on with keyboard no jumper mic  
.80 light on with keyboard no jumper mic cellular no sim  
.85 light on with keyboard no jumper mic cellular no sim audio  
the following with keyboard, cellular, microphone, USB audio, screen:  
the following also with ethernet disabled, added amplifier, full CPU:  
.87 connected and idle screen on  
1.02 connected and transmitting screen on  
.71 connected and idle screen off  
.87 connected and transmitting screen off  
1.46 peak loading kde transmitting screen on  
disabling ethernet only saves 30-40ma so barely worth it  
underclocking CPU only saves 10ma so not worth it

C0 power audit with 5 inch screen (amps)  
.20 idle  
.24 idle with hub  
.29 idle with hub/keyboard  
.30 idle with hub/keyboard/amplifier  
.68 idle with hub/keyboard/screen on  
.78 idle with hub/keyboard/screen on/cellular on/conservative  
.56 idle with hub/keyboard/screen on/cellular on/conservative/hdmi off  
.41 idle with hub/keyboard/screen off/cellular on/conservative/hdmi off  
.36 idle with hub/no keyboard/screen off/cellular on/conservative/hdmi off  
3800/360 = ~10.5 hours

C0 power audit with 5 inch capacitive screen (amps)  
no power usage change with hardware color controls  
xrandr brightness control cannot work because framebuffer driver lacks randr support  
xbacklight requires randr support also  
.76 idle with hub/keyboard/screen on  
.77 idle with hub/keyboard/screen on/cellular on  
.46 idle with hub/keyboard/screen on/cellular on/locked/screen off  
.41 idle with hub/no keyboard/screen on/cellular on/locked/screen off  
3800/410=~9.25 hours

C0 power audit with 7 inch screen (amps)  
1.06 idle screen on cellular off performance  
1.00 idle screen on cellular off conservative  
0.81 idle screen off cellular off conservative  
0.85 idle hdmi off cellular on conservative no battery  
0.37 idle hdmi off cellular on conservative no battery backlight off  
0.33 idle hdmi off cellular on conservative no battery backlight off no keyboard

Phase 2
-----

Pursuit of Thinness and New Wave failure

General model 15 issues  
fundamentally the problem relates to voltage drop  
the external unpowered hub is connected to a large device  
the other bus is connected to another large device  
this is a situation many computers probably cannot tolerate  
those that do use large gauge wires/circuit boards/voltage boosts

Specific model 15 issues  
voltage drop with battery connector  
voltage drop with barrel connector only  
hub may be heavily contributing to voltage drop  
soldering straight to power gpio is tedious  
soldering straight to power gpio is unreliable  
power switch will need to be added with gpio  
soldering hub and screen to board is tedious  
entire design is only 1cm thinner than pi size  
entire design is fairly wide for a 5" screen  
usb brownout with 340 when connecting  
e303 unreliability

-----

A number of competitors were evaluated:

up board  

untested arm boards - no odroid c2 because awkward sd location

The Lattepanda (original) series of SBC boards were chosen based on many factors as will hopefully be evidenced in the notes here.

-----

How do smartphone manufacturers make devices so thin and reliable?  
the overall power footprint for the device is smaller  
everything is on a single board and traces are better than wires  
furthermore the distances between critical components are shorter

-----

The ARM dilemma  
failure - USB implementation  
failure - power usage  
failure - standardization  
failure - bar to entry  
The only advantage is that they are cheap?  
typical arm sbc cost - $25  
typical x86 sbc cost - $100  
average us rent - $1400/month  
Controversial conclusion:  
ARM systems have no value unless you are near homeless

-----

Lattepanda (original) tips

bios level issues  
remove windows to make troubleshooting easier  
lower usb 2 port causes bios 9c error with screen  
usb 3 port causes bios 9c error with screen  
upper usb 2 port causes kernel enumeration error with screen  
fixes:  
change bios settings??? - probably not possible  
or  
change ports around??? - errors on all three  
or  
reset hub in software??? - problem is on screen end  
or  
add power switch to power lines on screen???  
only possible solution except for manual cycle  
has nothing to do with power surge  
is caused by screen getting power but no usb signal  
screen decides to give up on usb communication  
it works on arm because they start data and power at once  
switching ground fails because it goes through hdmi  
power line (red wire) must be switched after bootup  
the enumeration error remains at first but screen works after switch

-----

Power usage figures

device testing  
.2 amps cellular physical disconnect/screen off/shutdown  
1.28 amps cellular physical disconnect/screen on/performance  
1.7 amps idle cellular data/screen on/performance (313)???  
1.75 amps in call (313)???  
test usage cellular data/screen off/powersave (sleep mode)???  
test usage cellular physical disconnect/idling/screen off/powersave (manually enabled)

308 testing  
device may get hot enough to affect operation in a pocket  
indicative of how much power it uses  
may use an early inefficient chipset  
2.1 amps usage idling and 2.25+ while in a call  
linphone performance is abysmal  
cellular extender on: bandwidth consistently good, latency sometimes bad  
cellular extender off: latency still the same  
cellular extender reset: latency still the same  
all antenna testing failed  
in this area this 3g device does not have good latency

e303 testing  
was barely able to connect under same conditions  
somewhat worse latency with a consistent .3 connection in linphone  
minimal extra power usage  
main device was unusable during most testing  
yet the main device has maintained a perfect connection before with e303  
yet the backup device connection is perfect as well  
this demonstrates performance is highly variable  
at other sites the performance has been great or terrible  
the takeaway is that if you want something absolutely reliable this is not it

313 testing  
perfect linphone performance with consistent 4.7 connection  
.45 amps used  
miracle device

-----

future improvements - 1 brief black flash was noticed in testing  
remove shields and install heatsinks  
try adafruit powerboost x 2 power supply  
try yeeco medium x 1 power supply

New Device Proposal
-----

summary:  
model 15 unreliable because 1 amp regulator overloaded around 1.3 amp  
a single mini power supply would have no problem with this load  
model 16 branched off but these are "what if" plans in vein of model 15

-----

advantages:  
thinner  
more efficient  
less hot

-----

proposed build improvements:  
the sbc could be oriented with the hdmi connector at top to reduce width  
the sbc could also forgo i2s audio and use hdmi sound  
the cellular device could be mounted closer in with more reliable power

-----

using the odroid c0 a number of negatives would arise:  
having to maintain a kde4 and a kde5 codebase simultaneously  
going back to manual soldering of power and usb pins  
going back to usb logic unknowns  
going back to a slower speed processor  
going back to 1gb ram  
forgoing of battery monitoring

-----

wishlist items:  
no usb connectors as the odroid c0  
2gb ram  
powerful and easy to use battery charging  
working power management


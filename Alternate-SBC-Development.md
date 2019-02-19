Phase 1
-----

Hardware revisions of the Raspberry Pi have stagnated compared to competitors.  In addition, there were a number of additional problems related to the interaction between the Pi and accessories:

1. mystery linux restarts

2. mystery xorg restarts

3. cellular device Huawei 308 overheating/power draw/unreliability

4. cellular device Huawei 303 unreliability

5. SPI touch failure

6. poor battery life

7. overheating with Pi 3

-----

A number of competitors were evaluated:

1. Libre Board AML-S905X-CC (tested)  
no debian jessie images available  
no vesa resolution support for 800x480

2. wand pi (upcoming)  
previous boards supported freebsd

3. nano pi 2 - out of production  

4. nano pi s2 - in production/china post shipping

-----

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

Phase 2
-----

pursuit of thinness and new wave failure  
e303 too unreliable - could be due to voltage drops also  
usb low voltage failure with 340 when connecting  
this points to power delivery failures with c0

-----

General design issues  
fundamentally the problem relates to voltage drop  
the external unpowered hub is connected to a large device  
the other bus is connected to another large device  
this is a situation many computers probably cannot tolerate  
those that do use large gauge wires/circuit boards/voltage boosts

-----

Model 15 design issues  
problem: voltage drop with battery connector  
problem: voltage drop with barrel connector only  
problem: fundamental system limitations on usb  
problem: hub may be heavily contributing to voltage drop  
problem: soldering straight to power gpio is tedious  
problem: soldering straight to power gpio is unreliable  
problem: power switch will need to be added with gpio  
problem: soldering hub and screen to board is tedious  
problem: entire design is only 1cm thinner than pi size  
problem: entire design is fairly wide for a 5" screen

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

how do smartphone manufacturers make devices so thin and reliable?  
the overall power footprint for the device is smaller  
everything is on a single board and traces are better than wires  
furthermore the distances between critical components are shorter

-----

where do we go from here - a wasteland of failed parts and broken dreams?  
a pi size device would be good because we know we can build off of it  
a pi size device also has the potential for strong usb connections  
we also know that pi size devices have higher power requirements  
if we have to deal with higher power than we should consider x86  
we should also consider using hdmi audio or waveshare 4.3" with same

-----

chosen device - lattepanda (original)  
alternatives:  
up board  
untested arm boards - no odroid c2 because awkward sd location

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

5" screen USB power issues  
screen cuts out when cpu and cellular used heavily  
cannot reproduce with external power  
voltage drop at screen after switch is likely unacceptable  
this is made worse by onboard amplifier  
this is in no way a detriment to the USB power of the device  
very few devices could tolerate such a long USB chain  
possible fixes:  
adjust screen brightness knob - need to take apart - not good  
replace screen with 5" resistive - lacks amplifier - not good  
wire screen power directly to power supply  
/////  
wiring proposal 1 - implemented  
switch terminal 1 to power supply positive  
switch terminal 2 to screen main positive  
screen type a connector with disconnected positive  
ground connections normal  
the idea being that screen will take power direct from supply  
/////  
wiring proposal 2 - theorized  
switch terminal 1 to power supply positive  
switch terminal 2 to screen main and alternate positive  
screen type a connector with disconnected positive  
ground connections normal  
the idea being that alternate connection could have less resistance  
/////  
wiring proposal 3 - theorized  
micro usb input may be fundamentally incompatible with usb devices  
micro usb is worse than even one type a connector  
thus it may be incompatible with any and every usb device  
odroid c0 was better because it avoided micro usb  
odroid c0 was worse because it used a weak onboard 5v regulator  
with raspberry pi even direct 5v is irrelevant due to poor usb logic  
use odroid c0, odroid c2 or lattepanda with direct 5v connection  
36 awg - standard jumper wire gauge  
32 awg??? - gauge of cable connected to micro usb connected to lattepanda  
24 awg - best/maximum possible jumper wire gauge  
36 awg - 0.127mm  
24 awg - 0.508mm  
huge difference in wire gauge size  
voltage drop at 3.7 volts and 2 amps  
36:  
Voltage drop: 1.66  
Voltage drop percentage: 44.85%  
Voltage at the end: 2.04  
24:  
Voltage drop: 0.10  
Voltage drop percentage: 2.78%  
Voltage at the end: 3.6  
hardware 1: premade 24 awg jumper cable soldered to type a  
hardware 2: female dupont pin crimped to 24 awg cable soldered to type a  
connect directly to 5v power pins  
should be no need for any additional power wiring


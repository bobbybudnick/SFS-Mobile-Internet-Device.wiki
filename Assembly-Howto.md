**Model 1 Basic:**  

1. Individually charge lithium ion "cells" to 100% with test leads
2. Optional - break the plastic side opposite the sim card on the e303 for more room
3. Cut and strip all wires enough to twist together leaving enough length for errors
4. Twist all positive "cell" leads together
5. Twist all negative "cell" leads together
6. Bond lithium polymer (flat) batteries with silicone base heat sink compound
7. Twist positive power supply lead together with positive leads
8. Twist negative power supply lead together with negative leads
9. Twist female barrel plug positive lead together with positive leads
10. Twist female barrel plug negative lead together with negative leads
11. Locate amplifier power wire and twist negative together with negative leads
12. Locate amplifier power wire and twist positive together with positive leads
13. Solder and electrical tape all positive leads
14. Solder and electrical tape all negative leads
15. Locate amplifier signal wire and twist red and white leads together
16. Twist amplifier signal wires together with 3.5mm cable red and white leads
17. Twist amplifier signal black wire with raw or black wire in 3.5mm cable
18. Locate amplifier speaker wire and twist positive with speaker positive
19. Locate amplifier speaker wire and twist negative with speaker negative
20. Solder and electrical tape all signal wires
21. Solder and electrical tape all speaker wires
22. Attach pi GPIO to touchscreen GPIO
23. Attach HDMI jumper to pi and touchscreen
24. Attach USB microphone    
25. Attach right angle type a to right angle micro USB to right side of power supply
26. Tape both USB ports on power supply and install tightly to touchscreen
27. Attach right angle micro USB to pi    
28. Turn power supply off by holding button down for a few seconds
29. Plug in amplifier to speaker
30. Plug in amplifier to power supply    
31. Tape amplifier to top of power supply leaving room for micro SD
32. Electrical tape over side of battery pack to face pi
33. Tape speaker to opposite side of power supply from amplifier
34. Attach 4 1cm square double tape stacks at 4 corners roughly from pi CPU
35. Attach battery pack to pi with double stacked tape
36. Tape cellular device flat against touchscreen and close to power switch
37. Attach right angle male type a to female type a to pi
38. Attach right angle male type a to female type a to cellular device
39. Secure any excess wiring with tape   
40. Optional - connect small LED with resistor to gp21 and gnd

**Model 1 Full-featured:**  

build flashlight module with 2 diode/logic level mosfet/led/3 female jumpers  
build specialized usb splice assembly for flashlight/ADC/cellular device/amplifier  
build usb camera assembly by remove case/shorten cable/replace with right angle  
build notification led assembly with led/resistor/2 female jumpers        
build amplifier assembly with speaker/integral right angle signal connector  
build power assembly with batteries/connector/ADC sensor/board leads  
attach power board to screen flush with top edge and power switch  
connect main camera/5 gpio pins/touchscreen/hdmi jumper  
attach cellular device/attach adc/attach flashlight module/attach led assembly  
connect specialized usb splice assembly/bluetooth/adc power/adc gpio/cellular    
attach front camera to specialized and bluetooth usb connectors  
connect power assembly to adc sensor/amplifier  
attach batteries with heatsink cement/attach connector/attach batteries to pi  
connect microusb connector and power assembly board leads to power board  
attach amplifier upside down and over top power board/speaker opposite mic

**Model 1 Basic components**  
![](https://github.com/bobbybudnick/SFS-Mobile-Internet-Device/blob/master/WIN_20161013_080556.JPG)
**Model 1 Basic exploded view**  
![](https://github.com/bobbybudnick/SFS-Mobile-Internet-Device/blob/master/WIN_20161013_131853.JPG)

**Model Zero:**  
Tools:  
pliers, micro cutting pliers, micro drill bits, soldering gun, zip ties, duct tape, putty knife, silicone, superglue, mounting tape, tweezers
Notes:  
screen:  
use 4 inch SPI screen  
shorten header screen edge by 0.5mm and pi edge by 1.0mm  
carefully separate touchscreen from board with putty knife  
duct tape two parallel zip ties to table edge  
attach screen to zip ties with holes hanging over edge  
disassemble header top by pulling plastic top  
disassemble header bottom by pulling clamps while heating from bottom  
fix holes with micro drill bits  
solder shortened header on long side to touchscreen  
solder pi zero standard with tape supports to combined assembly  
protect pins on touchscreen with tape  
rebond touchscreen and board with silicone  
attach hdmi adapter and trim top flush with E303 and side flush with amplifier  
cellular:  
use Huawei E303  
trim length, sides, side opposite sim as short as possible  
remove entire case of cellular device  
tape sim card to cellular device  
place cellular device wherever possible  
audio:  
pi zero lacks analog audio but has i2s audio  
pi i2s audio lacks digital to analog conversion  
must use i2s amplifier  
use adafruit MAX98357  
use right angle gpio  
solder speaker directly to amplifier  
must use 5v power for amplifier because 3.3v is quiet and has static  
must use a 100k resistor between gain and ground for max volume  
volume is still noticeably less than the 3w drok analog micro amplifier  
i2s-mmap-overlay.dts must be compiled and added  
to compile overlays dtc must be patched  
comment out snd_bcm2835 in /etc/modules  
add device tree entries for hifiberry-dac and i2s-mmap in config.txt  
comment out dtparam entry for audio in config.txt  
add custom /etc/asound.conf  
place amplifier wherever possible  
hub:  
use 2 port OTG hub  
remove hub case  
remove strain reliefs  
strip hub input to bare connector  
strip port 1 to bare connector  
strip port 2 to bare connector or replace with 90 degree female  
if using original ports trim underside of hdmi adapter for more space  
place port 1 directly on top of hub to save space  
place hub wherever possible  
power:  
use single battery  
use Adafruit Powerboost 1000C  
does not charge properly thus an external charge connector is needed  
can be used for output and is the only board to come without built in connector  
directly wire power board to microusb and female dupont  
superglue instead of tape for better clearance  
place power board wherever possible

**Wiring notes:**  

Direct battery to amplifier wiring:
1. not optimal because amplifier does not get as much power  
2. not optimal because triggers phantom power on bug  
3. not optimal because may cause hardware failure on medium power board  
4. not optimal because causes drain when powered off  
*direct to usb is not optimal either because it uses up an entire port  
*one approach is to splice into the existing cable for the cellular device  
*another approach is to backfeed power from the screen micro USB connector

Audio without the buzz:  
(problem is a ground loop)  
(this is because the pi and amplifier share a power source)  
(this means dc power travels across the ac signal lines)  
(transformer based isolators avoid this by changing signal ground potential)  
(an optoisolator also works and is likely what real smart devices use)  
1. use "smof" brand slimline isolator  
2. take apart isolator casing  
3. use angled usb cable in direction opposite ethernet  
4. plug angled usb cable in bottom left usb port  
5. attach isolator to bottom of angled usb cable
6. attach right angle audio cable to isolator and pi
7. attach amplifier to isolator with right angle audio cable

**Flashlight module wide view** 
![](https://github.com/bobbybudnick/SFS-Mobile-Internet-Device/blob/master/WIN_20161123_112157.JPG)

**Flashlight module closeup view** 
![](https://github.com/bobbybudnick/SFS-Mobile-Internet-Device/blob/master/WIN_20161123_112224.JPG)

**Flashlight module wiring diagram** 
![](https://github.com/bobbybudnick/SFS-Mobile-Internet-Device/blob/master/FLASHLIGHT_WIRING.jpg)

**Specialized USB wiring diagram** 
![](https://github.com/bobbybudnick/SFS-Mobile-Internet-Device/blob/master/SPECIALIZED_USB_WIRING.jpg)

**Power assembly wiring diagram** 
![](https://github.com/bobbybudnick/SFS-Mobile-Internet-Device/blob/master/POWER_ASSEMBLY_WIRING.jpg)

**Model 16:**  

cut ethernet/usb mounting ears so board will lie more flat on screen  
thermal tape attached to screen  
board aligned 2cm from screen bottom left and just off left edge  
mini zip ties between board and screen mounting holes  
3d printed platform taped above screen buttons for battery  
3x18650 batteries soldered to power supply and charge connector  
3x18650 batteries in parallel attached to platform  
power supply taped to board away from main heatsink  
charge connector zip tied to upper left screen ear  
cellular device on top of battery flush with screen edge  
screen audio connector trimmed to fit standard jst connector  
connect jst connector on inside pins with red inside  
jst connector lightly superglued in place  
mini speaker soldered to jst connector  
switched micro usb to right angle connected to screen and upper usb2  
type a to right angle connected to microphone/hub and lower usb2  
type a to left angle connected to cellular device on usb3  
mini speaker taped to screen microusb connector  

**make parallel 3x18650 battery pack:**  
  
cut 3x6 inch lengths of 18 gauge speaker wire  
crimp .187" female spade connectors to speaker wire ends  
electrical tape three 18650 batteries together in middle  
attach spade connectors to soldering tabs and tighten with pliers  
secure connectors flush with battery sides with tape and glue  
attach positive leads together  
attach negative leads together


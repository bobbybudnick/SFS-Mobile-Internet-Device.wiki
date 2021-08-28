![](https://github.com/bobbybudnick/SFS-Mobile-Internet-Device/blob/master/WIN_20170818_142657.JPG)

This page tracks development of the shell, or first layer plastic case around the device.  This page mainly covers making a shell with a 3d printer but if you are good with a dremel tool there is nothing stopping you from modifying an existing project box.  If you would like a shell printed or modifications to a shell please create an issue.

New shell and printer  
Instone 3D Inventer Pro

Slic3r tips  
rotate 90 degrees for device shells  
change support to rectilinear for easier removal

Finishing tips  
carefully slide the device into the shell  
colored tape can be used to match the filament color and fill in gaps  
for better cellular performance/cooling the bottom can be left untaped

Spool notes  
spool naturally becomes more difficult to unspool when low on filament  
some clunking may be acceptable for higher speeds  
speed can be set on printer proportional to how much is left on spool

Troubleshooting  

stringy prints/sometimes bad layer adhesion/extruder clunking  
/////  
spool naturally becomes more difficult to unspool when low on filament  
/////  
change to 205c for second layer - no effect  
adjust speed - 35% fixes problem - make speed proportional to spool remaining  
change nozzle - not tried  
z-axis calibration - should only be for first layer problems  
/////  
some clunking may be acceptable for higher speeds  
separation starts with supports so speed can be adjusted to only print weak supports

prints balling up at print head  
/////  
clean nozzle and bed with alcohol - did not work  
try brim - worked well  
try raft - not tried  
try 25% speed - improved but not enough  
height calibration - improved but not enough  
adhesive on bed - not ideal  
new filament due to water contamination - expensive

Model Files  
Model 16:  
https://github.com/bobbybudnick/SFS-Mobile-Internet-Device/blob/master/Shell-3-3.stl  
Model 21/23:  
https://github.com/bobbybudnick/SFS-Mobile-Internet-Device/blob/master/Shell-9-3.stl

Model 16 Changelog  
original design  
/////  
add notches  
/////  
move button access hole towards tail 15mm  
add sleep switch access hole

Model 22 Changelog  
original  
/////  
expand width by 5mm  
equalize wing widths  
move cellular hole down 10mm  
expand sd/reset hole down 10mm  
add charging hole  
/////  
add screen power button hole  
add cooling holes  
expand charging hole

Model 20 Changelog  
original  
/////  
increase width by 8mm  
decrease wing width by 20mm  
/////  
increase width by 5mm  
increase length by 5mm

Model 21 and 23 Changelog  
original  
/////  
reduce wing widths by 6mm  
reduce top hole height by 10mm and increase width by 10mm  
increase overall width by 5mm  
reduce side hole length by 20mm and reduce height by 5mm  
/////  
increase side hole length by 19mm  
increase top hole height by 10mm  
/////  
(proposed) increase top hole width by 20mm  
(proposed) add hdmi notch for model 23

Device thickness audit  
model 1 (historical) - 1.25 inch  
model 9 - 1 inch  
model 9b - 1.25 inch  
model zero - .75 inch  
model 11 - 1.5 inch  
model 12 - 1 inch  
model 13 - .6 inch  
model 14 - .7 inch  
model 15 - .8 inch  
model 16 - 1.5 inch


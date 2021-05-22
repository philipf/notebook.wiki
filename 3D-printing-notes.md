# Fans

https://all3dp.com/2/ender-3-fan-upgrade-replacement/

## The PSU (power supply unit) fan
The Ender 3’s power supply fan has what’s certainly the noisiest fan on the machine.

Voltage:12v

Current: 0.2A

Dimension: 60x60x16mm

Make:

Size: 
Voltage: 24V

- https://www.amazon.com.au/s?k=Noctua+40mm+Fan&tag=all3dp0e-22
- https://www.robotdigg.com/product/401/12V-or-24V-6015-DC-Cooling-Fan

## The mainboard fan
24V
0.1A

Make: Creality brushless  
Dimensions: 40x40x10m


## The hot end fan

Size: Need a 40 x 10 mm
Voltage: 24V

The part cooling fan


## Bed leveling

```
G0 X74 Y31 ;Move to LF
G0 X235 Y31 ;Move to RF
G0 X235 Y206; Move to RB
G0 X74 Y206; Move to LB, base
```




Retraction settings

E    |          3.6 mm       |     45 mm/sec    |        0       mm      | 40 mm/sec       |  0 mm

F    |          3.6 mm       |     55 mm/sec    |        0       mm      | 40 mm/sec       |  0 mm

With Winsinn extruder

F    |          4.2 mm       |     55 mm/sec    |        0       mm      | 40 mm/sec       |  0 mm




## BL touch


### start g-code
```
; Ender 3 Custom Start G-code
G92 E0 ; Reset Extruder
G28 ; Home all axes
G29 ; Auto bed-level (BL-Touch)
G1 Z2.0 F3000 ; Move Z Axis up little to prevent scratching of Heat Bed
G1 X0.1 Y20 Z0.3 F5000.0 ; Move to start position
G1 X0.1 Y200.0 Z0.3 F1500.0 E15 ; Draw the first line
G1 X0.4 Y200.0 Z0.3 F5000.0 ; Move to side a little
G1 X0.4 Y20 Z0.3 F1500.0 E30 ; Draw the second line
G92 E0 ; Reset Extruder
G1 Z2.0 F3000 ; Move Z Axis up little to prevent scratching of Heat Bed
G1 X5 Y20 Z0.3 F5000.0 ; Move over to prevent blob squish
```


### end g-code
```
G91 ;Relative positioning
G1 E-2 F2700 ;Retract a bit
G1 E-2 Z0.2 F2400 ;Retract and raise Z
G1 X5 Y5 F3000 ;Wipe out
G1 Z10 ;Raise Z more
G90 ;Absolute positionning

G1 X0 Y{machine_depth} ;Present print
M106 S0 ;Turn-off fan
M104 S0 ;Turn-off hotend
M140 S0 ;Turn-off bed

M84 X Y E ;Disable all steppers but Z

```
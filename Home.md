### EEPROM Settings
```gcode
Send: M503
Recv: echo:  G21    ; Units in mm
Recv: echo:  M149 C ; Units in Celsius
Recv: 
Recv: echo:Filament settings: Disabled
Recv: echo:  M200 D1.75
Recv: echo:  M200 D0
Recv: echo:Steps per unit:
Recv: echo:  M92 X80.00 Y80.00 Z400.00 E120.50
Recv: echo:Maximum feedrates (units/s):
Recv: echo:  M203 X250.00 Y250.00 Z6.00 E17.00
Recv: echo:Maximum Acceleration (units/s2):
Recv: echo:  M201 X1000 Y1000 Z4 E750
Recv: echo:Acceleration (units/s2): P<print_accel> R<retract_accel> T<travel_accel>
Recv: echo:  M204 P500.00 R400.00 T400.00
Recv: echo:Advanced: S<min_feedrate> T<min_travel_feedrate> B<min_segment_time_us> X<max_xy_jerk> Z<max_z_jerk> E<max_e_jerk>
Recv: echo:  M205 S0.00 T0.00 B20000 X8.50 Y8.50 Z0.30 E4.00
Recv: echo:Auto Bed Leveling:
Recv: echo:  M420 S1
Recv: echo:Material heatup parameters:
Recv: echo:  M145 S0 H180 B70 F0
Recv: echo:  M145 S1 H240 B110 F0
Recv: echo:PID settings:
Recv: echo:  M301 P11.50 I0.50 D60.00
Recv: echo:  M304 P250.00 I18.00 D950.00
Recv: echo:Z-Probe Offset (mm):
Recv: echo:  M851 Z-2.90
Recv: ok
```

### Start Script
```gcode
M140 S[bed1_temperature] ; set bed temperature
M280 P0 S160 ; BLTouch alarm release
G4 P100 ; delay for BLTouch
G28 ; home
G29 ; auto bed leveling
G90 ; switch to absolute coordinates
G1 X100 Y10 F5000 ; center the head
G1 Z0 ; lower the head
M190 S[bed1_temperature] ; wait for bed temperature
M104 S[extruder0_temperature] T0 ; set extruder temperature
M109 S[extruder0_temperature] T0 ; wait for extruder temperature
```

### End Script
```gcode
M104 S0 ; turn off extruder
M140 S0 ; turn off bed
G91 ; use relative coordinates
G1 Z0.6 F5000 ; lift nozzle by 0.6mm
G90 ; use absolute coordinates
G28 X0 ; home X axis
G1 Y195 ; move Y axis to end position
M84 ; disable motors
M107 ; turn off fan
```
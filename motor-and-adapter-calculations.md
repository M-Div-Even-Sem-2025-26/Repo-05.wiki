7.1 MOTOR SIZING CALCULATIONS
MIXER DRUM MOTOR CALCULATIONS

Mass of PVC drum = 200 g

Mass of concrete/sand load = 500 g

Mass of shaft and coupler = 100 g

Total Mass = 800 g

Total Force

F=m×g
F=0.8×9.81
F=7.85N

Radius of drum

r=40mm=0.04m

Torque Required

T=F×r
T=7.85×0.04
T=0.314N−m

Factor of Safety = 1.5

T
total
	​

=0.314×1.5
T
total
	​

=0.471N−m
T
total
	​

=4.8kg−cm
Therefore:

The motor selected is a 12V DC Geared Motor capable of producing approximately 5 kg-cm torque with a current rating of 1A.

TILTING MOTOR CALCULATIONS

Mass of loaded drum = 800 g

Distance from pivot to center of gravity = 50 mm

F=0.8×9.81
F=7.85N

Torque Required

T=7.85×0.05
T=0.392N−m

Factor of Safety = 1.5

T
total
	​

=0.392×1.5
T
total
	​

=0.588N−m
T
total
	​

=6kg−cm
Therefore:

The motor selected is a 12V DC Geared Motor capable of producing approximately 6 kg-cm torque with a current rating of 1A.

7.2 POWER SUPPLY CALCULATIONS
Motor 1 (Mixer)

Voltage = 12V

Current = 1A

Power

P
1
	​

=V×I
P
1
	​

=12×1
P
1
	​

=12W
Motor 2 (Tilting)

Voltage = 12V

Current = 1A

Power

P
2
	​

=12×1
P
2
	​

=12W
ESP32

Voltage = 5V

Current = 0.25A

Power

P
3
	​

=5×0.25
P
3
	​

=1.25W
Total Power
P
total
	​

=12+12+1.25
P
total
	​

=25.25W

Applying Factor of Safety = 1.25

P
required
	​

=25.25×1.25
P
required
	​

=31.56W
Therefore:

A 12V, 3A Adapter is suitable for powering the Smart Construction Mixer Bot along with the ESP32 and L298N Motor Driver.

Components Selected
Component	Specification
Controller	ESP32 Wi-Fi Module
Motor Driver	L298N Dual H-Bridge
Mixer Motor	12V DC Geared Motor (5 kg-cm Torque)
Tilt Motor	12V DC Geared Motor (6 kg-cm Torque)
Power Supply	12V 3A Adapter
Communication	Wi-Fi Web Control
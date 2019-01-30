Branch 'pas': VESC-Pedelec

Hardware
* VESC 4.10
* 8 Magnet digital PAS-Sensor
* analog throttle control
* Crystalyte G-25 Hub-Motor
* 48V 500Wh Battery

Connect
* PAS-Sensor connected to the Servo Connector (K1) of the VESC
* a Pullup between the pwm-Signal and +5v on the K1 pad (6-10kohm smd 0603)
* throttle-control connected to adc1-connector on P3

Use
* Motor will not start when the wheel is not moving.
* not pedaling: only power up to 6km/h
* pedaling: cadence 0-40:20% 40-85:linear-20%-50% 85+:50% Power
* throttle control can boost the power up to 100%
* pedaling backwards: brake 99% power.

Configuration only in source-code (app_adc.c) in the moment

for VESC see: https://vesc-project.com

 
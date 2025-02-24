# HYBRID SHIP PROPULSION SYSTEM POWER MANAGEMENT AND HEALTH MONITORING

## Authors
- **Abazuonu Emmanuel**
- **Abidul Md Islam**
- **Andres Toala**

## Overview and Problem Statement
The development of engines for marine vessels has seen significant advances, focusing primarily on improving fuel efficiency, reducing emissions, and enhancing overall performance. One major trend is the shift towards hybrid propulsion systems that combine traditional internal combustion engines with electric motors. The coupling of these systems is complex and requires a management, monitoring, and predictive maintenance system that uses sensors and data analysis to monitor engine health in real-time, predicting potential failures before they occur and optimizing maintenance schedules. This integration of digital technologies such as IoT not only reduces downtime but also extends the engine's service life.

## Objectives
1. Monitor in real-time the speed, temperature, and vibrations of the electric engine.
2. Monitor in real-time the temperature and smoke of the Battery Energy Storage System (BESS) and active cooling system.
3. Activate fire detection and extinguishing system in BESS.

## Methodology
The electric propulsion system consists of an electric motor powered by a lithium battery system. The control system will send a signal when the batteries are about to "run out" and will cause the engine to slow down before shutting off. This will prevent loss of propulsion and give time to switch to the combustion propulsion system.

The monitoring system consists of recording speed, vibrations, and temperature in the electric motor and the propulsion shaft. These measurements will help determine if there are vibration problems that affect the deterioration of the propulsion shaft and the motor. Infrared temperature measurements in the bearing will help determine if there is a problem with the shaft alignment, since the friction of the shaft with the bearing will cause friction and an increase in temperature.

On the other hand, the battery system (BESS) is monitored with a temperature sensor that will activate the cooling system (fan) in case the permitted temperature increases.

## Materials
1. DC motor with encoder
2. Hall effect sensor to measure RPM
3. Motor driver L298N
4. Infrared Temperature sensor MLX90614
5. Vibration Sensor SW-420
6. Fan 12V or 5V
7. ESP822
8. Breadboard
9. Wires
10. Buzzer LED lights
11. Relay



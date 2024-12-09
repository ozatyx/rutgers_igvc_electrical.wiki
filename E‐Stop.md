# The E-Stop
An important part of Going Merry's operation is its E-Stop system. Safety counts for 1/6th of the IGVC judging criteria, so the E-Stop system must be rugged and work perfectly. This system is not here only to get points, it serves a practical purpose. Going Merry has a hard aluminum frame and high torque motors, so members must familiarize themselves with the E-Stop in order to not be ran over and hurt.

The system has 2 components, **mechanical** and **wireless**. Both components are located on the same circuit, which switches a relay. Their job is to break the circuit whenever they are triggered, causing the relay to disengage and kill the power to Going Merry's motors. A circuit diagram is located below.

## Mechanical
The mechanical E-Stop is composed of a large red button located on the rear of the robot. An E-Stop is triggered whenever the button is pressed down, and is disengaged whenever the button is twisted clockwise, springing the button back up.

## Wireless
The wireless E-Stop is composed of an on-board PCB and a handheld remote. The custom PCB can handle many tasks, one of which is the wireless E-Stop. Whenever the button for the E-Stop is pressed on the remote, it sends out a wireless signal. The PCB receives this signal and triggers one of its N-Type MOSFETS to turn off, triggering an E-Stop. 

Since the board uses N-type MOSFETS for its logic, there is an added safety feature where the board must receive power and turn on a GPIO pin in order to make the MOSFETS activate. If the board is not receiving power or is malfunctioning, the E-Stop will be engaged indefinitely, preventing any erratic behavior.
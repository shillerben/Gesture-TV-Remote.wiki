# Welcome to the Gesture-TV-Remote wiki!
Ordered the gesture sensors and the IR transmitters/receivers.

Tried to get gesture sensors to work, but we think we need to solder the pins for it to work.

We soldered the pins and got the gesture sensors to work. We learned one of the gesture sensors would not be good for our project, as it requires the motion to be very close to the sensor. We plan on one of our other 2 sensors for the project. 

We learned we could use 2 sensors at the same time so that we could have more potential gestures for users to use to control the TV. 

We realized we got the wrong type of IR receiver. We need to be able to receive codes from an IR transmitter.

We got the correct type of IR receiver. We have no way to test wether we can receive codes, like that from a TV remote, so we will bring a remote next time to test the receiver.

We have successfully received the TV remote hex code. We are trying to capture a hex code from the TV remote then play it back using our IR transmitter. We are running into issues. We were having trouble figuring out which Arduino pin to use for the IR transmitter. We are using 2 IR receivers. One to capture the remote code, and on the receive the code which is played back by our IR transmitter. 





Michael Taylor
Ben Shiller
Gesture Television Remote
Introduction
We propose a TV remote that uses gestures instead of buttons to control the TV. We will use sensors such as the SparkFun RGB and Gesture Sensor - APDS-9960 and ZX Distance and Gesture Sensor to enable the user to change channels, change volume, turn the TV on and off, and various other essential controls using only simple hand movements. The gesture sensors can be embedded in the arm of a recliner or couch. We will communicate with any TV using an IR transmitter. This would make our remote versatile as it could be connected to anything that can receive IR signals such as a DSLR camera, or speakers. We would need to use an amplifier to increase the IR transmitter strength. This would allow the remote to be more consistent and have a larger range. This can be done using a simple transistor amplifier.
Background
This project is part of our class CSCE 462. We will apply topics related to programming and circuit design from our previous courses. We will learn how to apply these topics in the real world and combine them to create single project. We had the idea because we knew that there are gesture sensors available for use. They are easy to interface with our microcontroller, a raspberry pi, and they are relatively inexpensive. We then thought to combine this with a IR transmitter to create a TV remote. This TV remote will be easy and fun to use, when compared to a normal TV remote. The functionality will be less than that of a traditional remote, but this will increase the ease of use for its intended functionality.


Objectives
Gesture sensor will communicate with raspberry pi when a gesture is performed.
The raspberry pi will then determine which gesture was performed, or if a recognized gesture was actually performed.
Build a amplifier for IR transmitter capable of transmitting to a TV from a few feet away.
Raspberry pi will communicate with IR transmitter to signal TV function.
System Design

Some examples of possible hand gestures and their corresponding TV input:
Hand Moving Up
Volume Up
Hand Moving Down
Volume Down
Hand Moving Left
Next Channel
Hand Moving Right 
Previous Channel
Hand Moving Toward Sensor
Power On/Off

Scope
By the end of the project we hope to have a prototype that can receive gestures, which will then trigger certain TV functions. This could potentially be placed in the arm of a chair to allow the device to be ergonomic and convenient for the user. This project has potential to help a disabled person interact with a TV. If a TV remote requires fine motor skills that a disabled person does not possess, a gesture-based system would be easier. It could also potentially help a blind person since it can be embedded in a chair arm and not get lost.
Timeframe
Phase
Dates
Description
Planning
3/4 - 3/21
Waiting on parts to be delivered. Planning out how our system will be designed.
Developing
3/22 - 4/19
Build functioning prototype.
Fine-tuning
4/20 - 4/24
Work out presentation and fine details of project.

Parts Sourcing
SparkFun RGB and Gesture Sensor - APDS-9960
sparkfun.com
$14.95
ZX Distance and Gesture Sensor
sparkfun.com
$24.95
DFRobot 3D gesture sensor
dfrobot.com
$16.00
Jumper wires
amazon.com
$11.99
Prototype solder boards and header pins
amazon.com
$13.29
Arduino Uno R3
amazon.com
$20.69
IR LEDs and Receivers
amazon.com
$5.28
Power Supply for Arduino
amazon.com
$10.90
Breadboard Power Supply
amazon.com
$7.49

Key Stakeholder
Client: Jyh Liu
Sponsor: Jyh Liu
Scheduled Meetings
We will meet at least three times per week. Once during our lab time on Friday. We will also meet during class times on Monday, Wednesday, and Friday. We are both available to meet on the weekends if required.
Communication
We will mainly communicate through text messages and email. We have set up a github repository at https://github.com/shillerben/Gesture-TV-Remote
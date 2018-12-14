# Overview of the system

The workcell operation consists mainly of a UR5 robot collecting Lego bricks of different colors and sizes, which are coming off sliders. Then, they are placed in a box, one for each order, and sent out of the workcell using another slider. Every order, with the number of each type of brick that has to be packed, is determined in a central server, which is common to each of the workcells in the lab. Lego bricks are inspected with a smart camera. All components are controlled from a PLC, except from the client manager connected to the server, which is implemented in a Raspberry Pi, and safety components which are handled by their own PLC.

![system](https://github.com/CVH95/RSD2018/blob/master/RSD2018/imgs/system.png)

## Components:

 - UR5 robot.
 - CB1 UR controller.
 - Compressed-air driven gripper.
 - Raspberry Pi.
 - Beckhoff PLC.
 - Safety PLC.
 - Light Curtain.
 - Light tower indicators.
 - Emergency buttons.
 - PMMA cover.
 - Box slide feeder.
 - Lego slide feeder.
 - Output package Slider.
 - Smart camera.

## Physical layout

![layout](https://github.com/CVH95/RSD2018/blob/master/RSD2018/imgs/layout.png)
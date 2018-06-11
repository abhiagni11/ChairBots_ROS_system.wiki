# Welcome to the ChairBots_ROS_system wiki!

This wiki is intended to provide userguides and source code for the ChairBot software. It currently includes information about installing and running ROS, controlling one or many chairs with a PS4 controller, and we will continue to add information about sensor installation, and autonomy as we develop them.

Before you explore the software, feel free to visit this [ChairBot Building Guide](https://secure.engr.oregonstate.edu/wiki/charisma/index.php/Main/ChairBot-Fabrication)

Now that you have your ChairBot, this is what you need to make it do stuff:
0. [ChairBot Software Overview]
1. [Installing ROS]
2. [Turning ChairBot On]
2. [Controlling ChairBot with a PS4 Controller]
3. [Controlling multiple ChairBots with P34 Controller]
4. [Adding an Arduino to ChairBot - Hello World LED!]
5. [Controlling ChairBot with local Touch Sensors]
6. [Adjusting Seating with local Touch Sensors]

 - rootic chairs. These chairs have a 'hacked' neato robot (we are using Neato-Botvac D80 and this repo contains drivers for this model, we haven't tested these drivers on any newer versions of neatos) and an IKEA chair. This wiki will provide instructions for:

1. [Parts required](https://github.com/abhiagni11/ChairBots_ROS_system/wiki/1.-Parts-Required) for building the robot.
2. [Assembly](https://github.com/abhiagni11/ChairBots_ROS_system/wiki/2.-Assembly) guide, esp. for the electronics.
3. How to [install/use](https://github.com/abhiagni11/ChairBots_ROS_system/wiki/3.-ROS-Communication) ROS-based codebase.
4. How the 'current' [interface](https://github.com/abhiagni11/ChairBots_ROS_system/wiki/4.-Interface) works.

Finally, this repo+wiki will enable you to:

1. Incorporate multiple number of ChairBots in your system. 
2. Control all of them using just one or many PS4 controller/s.

_Additionally_

3. LOCAL CONTROL: by using onboard touch sensors (sensing) and LED (feedback). The current codebase has an option to map motion commands to touch sensors touched.
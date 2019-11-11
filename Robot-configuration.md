RCS defines a format for describing the configuration of a robot.

The configuration contains the name of the robot and any components on the robot, for example, a servo and an LED.

The reason robots are described like this is to facilitate code generation on the Arduino and help with simulation and type safety. You won't be able to tell a robot to turn its left motor on if you've not told it that it has a left motor.

`rcs-robot-config` is a program that will let you generate and edit these configurations, to avoid dealing with the JSON yourself. `rcs-robot-config -i <robot>.json` opens it in interactive mode, i.e. with a GUI.

There's an example configuration [in the repository](/Robosoc-Southampton/RCS/blob/master/example/robot.json).
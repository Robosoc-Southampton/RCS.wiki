RCS defines formats for describing the configuration of a robot and definition of components.

A robot configuration contains the name of the robot and any components on the robot, for example, a servo and an LED.

The reason robots are described like this is to facilitate code generation on the Arduino and help with simulation and type safety. You won't be able to tell a robot to turn its left motor on if you've not told it that it has a left motor.

`rcs-robot-config` is a program that will let you generate and edit these configurations, to avoid dealing with the JSON yourself. `rcs-robot-config -i <robot>.json` opens it in interactive mode, i.e. with a GUI.

There's an example robot configuration [in the repository](/Robosoc-Southampton/RCS/blob/master/example/robot.json).

Component definitions contain the source code (header and source) for a component as well as configuration which describes which methods and attributes it has.
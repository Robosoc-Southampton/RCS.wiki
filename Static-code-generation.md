Code can be generated for the Arduino that makes it follow a static routine.

The routine is comprised of instructions that are one of
* wait(delay)
* forward(distance)
* turn(angle)
* call(component, method, params...)

For example,

```
wait 100ms
forward 20cm
led1.on
motors.setLeftMotorSpeed 100
```

Assuming you have a robot configuration file `robot.json` and components in `components/`, you can write instructions written like they are above to a file `instructions.txt` and run the following command

```bash
rcs-gen -s instructions.txt robot.json components/*
```

The syntax of the command is

```bash
rcs-gen
    [-s <static routine file>]
    [-nc]
    -o <output directory>
    -r <robot configuration file>
    -c <component configurations...>
```

This will create a folder `./arduino` containing an `arduino.ino` file that you can open in the Arduino IDE and compile/upload.

The code generated will include everything needed to operate the components, drive using PID, and run the routine described in the `instructions.txt` file.
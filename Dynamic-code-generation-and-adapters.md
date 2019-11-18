So far, all the code generation has been for a static routine, i.e. something described in `instructions.txt`.

The real use of RCS is from its dynamic control, that is, controlling a robot from some high-level language like Python or Kotlin.

For generating Arduino code that accepts remote commands, use `rcs-gen` as before, but without the `-s` parameter. For example,

```
rcs-gen -o out -r robot.json -c components/*
```

However, you still need to have some code in the high-level language to control the robot and a way of linking the two up.

For generating the high-level controller, use another similar program `rcs-genc`.

```bash
rcs-genc -o <output folder> -l <language=python|kotlin> -r <robot configuration file> -c <component definitions...>
```

This will create files, written in the language given, to control a robot and its components. The controller will be a class, for example `PrimaryController` for a robot named `"primary"`, with methods `forward(distance)`, `turn(angle)`, `wait(delay)` and also fields for each of the components that might let you do something like `controller.led1.on()` in a type-safe manner.

Note, when creating one of these controllers, you need to pass in a hostname and a port (IP/internetty things). So how does it get to the robot?

Adapters are programs that accept TCP connections (IP/internetty things) and do something with them. They're that flexible. The one of interest right now is `rcs-bluetooth-adapter`, which forwards messages from the connections it gets via Bluetooth to a robot, allowing remote control of a physical robot.

The reason the controllers that are generated don't directly do Bluetooth is, partly, because Kotlin doesn't like doing Bluetooth and I like Kotlin, but also to increase the flexibility of the system. If you wanted, you could run `rcs-simulator-adapter` instead of `rcs-bluetooth-adapter` and the exact same code for controlling the robot would be controlling a virtual robot instead of a physical one. That is, you run your program for controlling a robot, and it doesn't matter if you're controlling a physical robot or a simulated one, your program runs exactly the same, and you don't need to change anything. It also means multiple people can connect to an `rcs-bluetooth-adapter` over, for example, a mobile hotspot, and all control a robot at once, even if they don't have Bluetooth on their own machine.

`rcs-bluetooth-adapter` just takes a port and a MAC address of a paired robot.

```bash
rcs-bluetooth-adapter 1234 00:0a:95:9d:68:16
```

## Summary

* Generate dynamic Arduino code using `rcs-gen` without the `-s` parameter.
* Generate controller code using `rcs-genc` with a language of your choice.
* Run an adapter like `rcs-bluetooth-adapter`
* Use the generated controller code in your own code to control a robot using a nice API.
# Index

* [Terminology](#terminology)
  * [Controller](#controller)
  * [Adapter](#adapter)
* [File formats](#file-formats)
  * [RCS instruction format](#rcs-instruction-format)

# Terminology

## Controller

A controller is a class generated using `rcs-genc` that can control a robot.

## Adapter

An adapter is a program that can be connected to via a controller to control something. Some adapters that come with RCS are
* `rcs-bluetooth-adapter` - control a robot via bluetooth
* `rcs-log-adapter` - print control requests to the terminal
* `rcs-static-adapter` - write instructions to a file in the RCS instruction format

# File formats

## RCS instruction format

Contains a static list of instructions for a robot. One instruction per line. Instructions are one of:

* `wait <delay>`
* `forward <distance>`
* `turn <angle>`
* `call <component> <method> <parameters...>`

`delay` may be in milliseconds or seconds (`ms`, `s`)

`distance` may be in millimetres, centimetres, or metres (`mm`, `cm`, `m`)

`angle` is in degrees (no suffix)

call parameters are all integers.
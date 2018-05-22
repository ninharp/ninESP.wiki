## What is ninESP?

ninESP is a modular firmware for ESP8266 SoC based on SmingFramework.

It is designed for easy usage and a wide range of supported devices.
You can attach a lot of different kinds of sensors to your board and easily configure
it over the integrated webinterface.
ninESP itself can't do the most things from its own, it is meant as a MQTT client only
which react or publish on topics you assign.
Over MQTT then it can switch relays, control a LED Matrix, retrieve telemetry data from any analog sensor, ...

You can find all currently supported modules/sensors on the Supported Peripheral page.
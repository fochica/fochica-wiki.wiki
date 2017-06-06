# Welcome to the Fochica wiki!

Fochica™, Forgotten Child in Car Alert, is a no hassle, low cost and extensible system that helps prevent forgetting children in vehicles. The system is open source and open hardware. This wiki will contain the instructions and guides for building and using a Fochica. If you are new to Fochica or if you are looking for other information, please see the [Fochica website](http://fochica.com).

If you have questions or comments about the contents of this wiki, please open a new [issue](https://github.com/fochica/fochica-wiki/issues) on GitHub.

## Building a Fochica

Fochica is an extensible system. If you are building your first Fochica or if you are beginner electronics hobbyist it is strongly recommended to start with the "Basic build".

### Basic build

[[The basic build|Basic build]] supports one child seat, a maximum of one parent connected at the same time and two specific sensors; a capacitive sensor and an on/off sensor at the chest buckle. You can choose to not build/use one of the sensors.

Alternative: this [Fochica instructable](https://www.instructables.com/id/Fochica-Forgotten-Child-in-Car-Alert/) provides good, high level instructions for building a simple Fochica device.

### Intermediate builds

These builds are relatively easy to do. They are supported by the code base and only need minimal changes to enable them.

[[Adding a second BLE module|Second BLE]] - so two parents can be connected at the same time to one device  
[[Adding a second seat|Second seat]] - if you drive two kids in the same car  
[[Using the device as a mere reminder|Reminder mode]]  
[[Adding a car battery discharge protection|Discharge protection circuit]]  
[[BLE extension cable]] - to increase Bluetooth range and make connection status easily visible

### Advanced modifications

[[ProtoShield build]] - A Fochica shield on an "off the shelf" PCB  
[[Using an Arduino Mega|Arduino Mega]] - Allows for SD card, hardware serial, additional sensors, etc  
[[Build with real-time clock (RTC)]]  
[[Adding a third BLE module]]  
[[Adding additional sensors or integrating new type of sensors|Sensors]]  
[[Adding external triggers in response to alerts or device state|Extending with external circuitry]]  
[[Adding an indicator LED|Indicator LED]] - to visually show the various states of the system

## Using a Fochica

### Troubleshooting

[[Connectivity issues|Troubleshooting connectivity]]

### Android App guide

[[Installation and initial setup|Android App setup]]  
[[UI guide||Android app UI]]

## Resources

[Hackaday.io project page](https://hackaday.io/project/20902-fochica-forgotten-child-in-car-alert)  
[Disclaimer](https://github.com/fochica/fochica-arduino/blob/master/DISCLAIMER.md)

### Your builds

[Send them in!](http://fochica.com/contact-us/)
This page sums up the most frequently encountered issues for different wireless modules and protocols.

## Troubleshooting summary

| Symptom | Error code | Cause |
| ------- | ---------- | ----- |
| Erratic behavior, instability | any | [Hardware issues](https://github.com/jgromes/RadioLib/wiki/Troubleshooting-Guide#hardware-issues) |
| Reset on transmit | N/A | [Insufficient power supply](https://github.com/jgromes/RadioLib/wiki/Troubleshooting-Guide#insufficient-power-supply) |
| Unable to initialize | -2 or -16 | [Incorrect SPI interface](https://github.com/jgromes/RadioLib/wiki/Troubleshooting-Guide#incorrect-spi-interface), bad pinout |
| Receiver timeout | -6 | [Blocking receive mode](https://github.com/jgromes/RadioLib/wiki/Troubleshooting-Guide#receiver-timeout) |

## Hardware issues

### Bad logic level voltage

Some Arduino boards (especially the older ones based on ATmega MCUs, such as Arduino Uno or Arduino Nano) have a 5V logic level. This means that on digital pins such as SPI, logic 1 is represented by a voltage level of 5V. However, most commonly used radio modules **DO NOT** tolerate 5V logic! In these cases, you have to use a logic level converter, such as [this one](https://www.sparkfun.com/products/12009).

If you ignore this, your radio module might appear to be working, but can behave erratically and eventually, it will most likely stop working altogether.

### Insufficient power supply

Most Arduino boards include a voltage regulator that outputs regulated voltage. Usually, it is not a good idea to use this regulator to power your wireless module, as on higher output power settings, the regulator might not be able to provide enough power for both the Arduino as well as the radio module. Typical symptoms of insufficient power are the Arduino/MCU resetting when trying to transmit.

Use a dedicated, properly filtered linear (not switched!) regulator to power the radio.

## Configuration issues

### Incorrect SPI interface

Some platforms support multiple SPI interfaces. If you do not use the correct one, RadioLib will not be able to initialize the module (typically ending in a -2 or -16 error code). See [this wiki page](https://github.com/jgromes/RadioLib/wiki/Basics#non-standard-spi-setup) for details on how to select the correct SPI interface.

## Usage issues

### Receiver timeout

The `receive` method is a blocking method - this means that it will block executuion until an event occurs. In case of RadioLib, this is either packet being received, or a timeout. IF the method finishes with a timeout, it will report a -6 error code. However, this can be expected if there were no packets received during the receive window.
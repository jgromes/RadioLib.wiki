This page contains requirements of the major public API methods. Its purpose is to avoid scope creep and generally not losing track of which features should be implemented by a given method, and which ones not.

## `begin`

The method shall perform, in order:
* initialize internal `Module` instance
* initialize IRQ and GPIO pins as inputs
* set SPI configuration and command structure properties
* initialize any other module-specific member variables
* reset the module and attempt to verify connection
* set mode to standby or idle
* attempt to automatically detect and configure module oscillator
* configure publicly inaccessible settings
* configure settings which are part of the modem configuration structure
* configure settings which are not part of the modem configuration structure

## `startReceive`

During Rx mode staging, the method shall perform, in order:
* determine modem type
* set configuration specific to modem and header types
* set IRQ configuration and mapping to DIO
* clear IRQ flags
* set Rx timeout based on Rx mode (single vs continuous, if supported)
* launch Rx mode

During Rx mode launching, the method shall perform, in order:
* set Rx switch state
* send radio Rx command

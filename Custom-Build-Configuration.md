# Custom Build Configuration

RadioLib supports many different Arduino cores, but sometimes it may be beneficial to define your own "platform". This can be achieved by in the [BuildOpt file](https://github.com/jgromes/RadioLib/blob/4ad5261a8333eabb7af332fc60df5e007bf22647/src/BuildOpt.h#L32-L52). First, the macro `RADIOLIB_CUSTOM_PLATFORM`must be defined.

Then, custom configuration can be changed in the section below that macro. Custom platform definition will override automatic platform detection.

```c++
// name for your platform
#define RADIOLIB_PLATFORM                             "Custom"

// the following parameters must always be defined
#define RADIOLIB_PIN_TYPE                           uint8_t
#define RADIOLIB_PIN_MODE                           uint8_t
#define RADIOLIB_PIN_STATUS                         uint8_t
#define RADIOLIB_INTERRUPT_STATUS                   RADIOLIB_PIN_STATUS
#define RADIOLIB_DIGITAL_PIN_TO_INTERRUPT(p)        digitalPinToInterrupt(p)
#define RADIOLIB_NC                                 (0xFF)
#define RADIOLIB_DEFAULT_SPI                        SPI

// the following must be defined if the Arduino core does not support SoftwareSerial library
//#define RADIOLIB_SOFTWARE_SERIAL_UNSUPPORTED
//#define RADIOLIB_HARDWARE_SERIAL_PORT               Serial1

// the following must be defined if the Arduino core does not support tone function
//#define RADIOLIB_TONE_UNSUPPORTED
```
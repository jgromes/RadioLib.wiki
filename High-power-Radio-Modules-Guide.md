This page shows how to use radio modules with builtin power amplifier stage, external to the radio transceiver itself. The basic concept of these modules is that the power output of single-chip transceivers is limited, usually at around 20 dBm. To get higher output power, such as 30 dBm, an external PA is required. The overall simplified architecture of the high-power module then looks like this:

```
      +--------------------------------------------+
      |                High-power module           |
      |                                            |
      |   +----------------+      +-------------+  |
SPI <---> | Transceiver IC | ---> | External PA | ---> Antenna
      |   +----------------+      +-------------+  |
      |                                            |
      |                                            |
      +--------------------------------------------+
```

RadioLib can only interface with the transceiver IC. The rest of the setup (external PA, filters, RF switches etc.) can be entirely different on each module, and so it's up to the user to know the gain of the external PA that's being used. However, RadioLib supports configuring this gain via two methods:

* `int16_t PhysicalLayer::setOutputPowerOffset(int8_t offset);` - for simple cases where the offset is a single constant number, positive for gain, negative for loss.
* `int16_t PhysicalLayer::setOutputPowerOffset(const int8_t* lut, size_t steps);` - for more complex cases where the offset is a function of the input power. The lookup table msut start from the lowest possible output power for that radio, be monotonically non-increasing (the next value in the table is always the same or smaller than the previous one) and be in 1 dB steps.

An example of simple usage using a +5 dB amplifier is below:

```c++
SX1272 radio;
radio.setOutputPowerOffset(5); // must be called before begin!
ConfigLoRa_t cfg;
cfg.frequency = RADIOLIB_UNIT_MEGA(868);
// usually, maximum possible output from SX1272 is +20 dBm
// with the +5 dB gain, it is now +25 dBm
cfg.power = 25;
int state = radio.begin(cfg);
(...)
```

More complex example using a realistic lookup table (from [Meshtastic firmware repository](https://github.com/meshtastic/firmware/blob/332b5b0a2c4fec2896de3c5fa63f46d5cd05ea98/src/configuration.h))

```c++
SX1262 radio;
const int8_t pa_lut[] = {
  14, 14, 14, 14, 14, 14, 14, 14, 14, 14, // -9 to 0
  14, 14, 14, 14, 14, 14, 14, 14, 14, 14, // 1 to 10
  14, 14, 13, 13, 13, 12, 12, 11, 10, 9, 8, 7, // 11 to 22
};
radio.setOutputPowerOffset(pa_lut, sizeof(pa_lut)); // must be called before begin!
ConfigLoRa_t cfg;
cfg.frequency = RADIOLIB_UNIT_MEGA(868);
// usually, maximum possible output from SX1272 is +22 dBm
// using the LUT, the actual radio output will be 11 dBm
cfg.power = 25; 
int state = radio.begin(cfg);
(...)
```

## List of high-power modules
The following is a list of all currently available high-power radio modules, with PA part numbers (if available).

* Ebyte E22-400M30S
  * SX1268 LoRa module, 400 MHz band
  * H0606E PA, roughly +12.5 dB gain (frequency-dependent, see datasheet)
* Ebyte E22-900M30S
  * SX1262 LoRa module, 900 MHz band
  * YP2233W PA, +7.25 dB dB gain
  * See https://github.com/S5NC/EBYTE_ESP32-S3/blob/main/power%20testing.txt for measured gain
* Ebyte E220-900M30S
  * LLCC68 LoRa module, 900 MHz band
  * YP2233W PA, +7.25 dB dB gain
* [Dorji DRF1268TL](http://dorji.com/products-detail.php?ProId=73)
  * SX1268 LoRa module
  * unknown PA
* G-Nice RF 1268F30
  * SX1268 LoRa module
  * unknown PA
* [HopeRF RFM98PW](https://www.hoperf.com/modules/lora/RFM98P.html)
  * SX1278 LoRa module
  * unknown PA
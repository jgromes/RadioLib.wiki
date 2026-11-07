## Radio compatibility

LoRaWAN works without limitations on the following radios:
* SX126x series
* LR11x0 series
* LR20xx series

### Using an SX127x
1. The interrupts on the SX127x series are spread across multiple interrupt pins. The interrupt signals used by RadioLib (and are standard in LoRaWAN) require signals that are used on both DIO0 and DIO1. RadioLib's LoRaWAN however expects all interrupts to arrive through the same interrupt pin. Therefore, you must connect DIO0 and DIO1 using some jumper wire or trace.  
If you do not interconnect DIO0 and DIO1, the device will fail to catch any downlink that is sent on Rx2 (except on very fast datarates), and use excessive power.
2. The SX127x cannot receive downlinks longer than 64 bytes when using the FSK datarate. The internal FIFO in FSK mode is only 64 bytes. In theory, longer frames can be received using streaming, but this is not implemented in the LoRaWAN stack. You should not use FSK datarates on SX127x.

This page lists all the modules currently supported by RadioLib. It also shows which protocols can be used on each of the modules and the wiring without RadioShield.

***

## CC1101
### Sub-GHz FSK radio module 
**Supported features:** Blocking & Interrupt-driven Receive/Transmit; Address Filtering  
**Supported protocols:** Plain FSK, RTTY, Morse Code  
**Standalone wiring:** Arduino SPI + 1 digital pin required (connected to GDO2 on the module)  
**Examples folder:** https://github.com/jgromes/RadioLib/tree/master/examples/CC1101  

***

## ESP-07
### ESP8266-based WiFi module
**Supported features:** Joining AP; Sending/Receiving data via TCP & UDP  
**Supported protocols:** HTTP, MQTT  
**Standalone wiring** SoftwareSerial (any two Arduino pins)  
**Examples folder:** https://github.com/jgromes/RadioLib/tree/master/examples/HTTP  

***

## HC-05
### Bluetooth module
**Supported features:** All methods supported by Serial class  
**Supported protocols:** -  
**Standalone wiring** SoftwareSerial (any two Arduino pins)  
**Examples folder:** https://github.com/jgromes/RadioLib/tree/master/examples/HC05  

***

## JDY-08
### BLE module
**Supported features:** All methods supported by Serial class  
**Supported protocols:** -  
**Standalone wiring** SoftwareSerial (any two Arduino pins)  
**Examples folder:** https://github.com/jgromes/RadioLib/tree/master/examples/JDY08  

***

## RF-69
### Sub-GHz FSK radio module
**Supported features:** Blocking & Interrupt-driven Receive/Transmit; Address Filtering; Hardware AES Encryption  
**Supported protocols:** Plain FSK, RTTY, Morse Code  
**Standalone wiring** Arduino SPI + 2 digital pins required (connected to DIO0/DIO1 on the module)  
**Examples folder:** https://github.com/jgromes/RadioLib/tree/master/examples/RF69  

***

## SX1231
### Sub-GHz FSK radio module
**Supported features:** Blocking & Interrupt-driven Receive/Transmit; Address Filtering; Hardware AES Encryption  
**Supported protocols:** Plain FSK, RTTY, Morse Code  
**Standalone wiring** Arduino SPI + 2 digital pins required (connected to DIO0/DIO1 on the module)  
**Examples folder:** https://github.com/jgromes/RadioLib/tree/master/examples/SX1231  

***

## SX126x
### Sub-GHz FSK & LoRa radio module
**Supported features:** Blocking & Interrupt-driven Receive/Transmit; Address Filtering (FSK-only);  Channel Activity Detection  
**Supported protocols:** Plain FSK, Plain LoRa, RTTY, Morse Code  
**Standalone wiring** Arduino SPI + 2 digital pins required (connected to DIO1/DIO2 on the module)  
**Examples folder:** https://github.com/jgromes/RadioLib/tree/master/examples/SX126x  

***

## SX127x/RFM9x
### Sub-GHz FSK & LoRa radio module
**Supported features:** Blocking & Interrupt-driven Receive/Transmit; Address Filtering (FSK-only);  Channel Activity Detection  
**Supported protocols:** Plain FSK, Plain LoRa, RTTY, Morse Code  
**Standalone wiring** Arduino SPI + 2 digital pins required (connected to DIO0/DIO1 on the module)  
**Examples folder:** https://github.com/jgromes/RadioLib/tree/master/examples/SX127x  

***

## XBee S2B
### 2.4 GHz radio module
**Supported features:** Blocking Receive/Transmit; Transparent Mode  
**Supported protocols:** ZigBee  
**Standalone wiring** SoftwareSerial (any two Arduino pins) + 1 digital pin optional (connected to RESET on the module)  
**Examples folder:** https://github.com/jgromes/RadioLib/tree/master/examples/XBee  
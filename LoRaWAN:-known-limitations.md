## Known limitations

Class A is fully implemented. Class B is not implemented as there are approximated to be zero users for Class B.

### Class C
RadioLib's LoRaWAN uses one massive 'shortcut' in Class C mode. Where in theory a device should listen for a downlink on RxC(1), then Rx1, then RxC(2), then Rx2 and then finally at RxC(3) after transmitting an uplink, the implementation in RadioLib stops this sequence upon the first received downlink and then goes on to the final RxC(3). As an example, say the LNS transmits a downlink at both RxC(1) and Rx2. RadioLib catches the RxC(1) downlink and returns this as the downlink corresponding to the uplink, and skips straight to the end by opening RxC(3). It does not listen on Rx1 nor Rx2, and subsequently fails to receive the downlink on Rx2.  
In practice, this has almost negligible impact as such situations are extremely rare - and if they were to occur, it is unlikely to happen twice in a row. Just keep an eye out. Mostly, we just cannot get the current implementation through the certification suite as it requires the device to receive all downlinks.
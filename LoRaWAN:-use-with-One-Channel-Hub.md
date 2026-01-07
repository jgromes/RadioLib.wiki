## About a One Channel Hub (gateway)
RadioLib is fully compatible with a One Channel Hub (OCH) 'gateway'. Note that this is _**not**_ a Single Channel Gateway / Packet Forwarder. The One Channel Hub is an official implementation by Semtech which is supported by The Things Stack or can be implemented into Chirpstack or other Network Servers.

Semtech released two documents on this for more information and further reference:
* [AN1200.94: LoRaWAN Theory for One-Channel Hub](https://semtech.my.salesforce.com/sfc/p/E0000000JelG/a/RQ000005dqn4/HobR.KifrmqWNy0bUjfceXByxDWzvwtR37OE5EouVu8)
* [AN1200.96: One-Channel Hub Hardware and Regulatory Aspects](https://semtech.my.salesforce.com/sfc/p/E0000000JelG/a/RQ000005j0gw/JWz6gER7sl1lzxdkmMdhxIG1QQLkU.uv030GMlHIado)

The firmware for a One Channel Hub can be found in one of their repositories: [Lora-net/one_channel_hub](https://github.com/Lora-net/one_channel_hub).

## Using RadioLib with a One Channel Hub
You can use RadioLib with minimal modifications and a few seconds of patience. If you want to use the EU 868.1MHz plan for instance, you should select this plan on the Network Server as well, but for your device you can simply select the full EU868 plan. This means that your device will transmit JoinRequests on three frequencies alternating, among which the 868.1MHz that is in the OCH-plan. This means that it may transmit some unheard JoinRequests, but once it joins, it will automatically revert to a single channel as soon as one uplink arrives. (The first uplink may also take up to three transmissions among the three different frequencies.)

Two important details regarding the datarate (Spreading Factor): a OCH only listens on one spreading factor. This means that you must also fix the datarate on your device, and disable ADR on your Network Server. On your device, you must set the datarate before joining:

```cpp
node.setDatarate(5); // = SF7 which is the OCH default, make sure it matches your OCH configuration
node.activateOTAA();
```

To disable ADR on your Network Server, refer to your NS' guide. For The Things, the steps are listed here:
* End-device -> Settings
* Network layer -> press the expand button
* Advanced MAC settings
* Adaptative data rate (ADR)-> select `Disabled` or `Static Mode` with `ADR data rate index` configured to the one used by the OCH, and `ADR number of transmissions` set as wanted.

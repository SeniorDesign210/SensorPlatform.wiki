The platform uses a pair of XBee S1 radios made by digi to facilitate wireless communication. [https://www.digi.com/support/productdetail?pid=3257](https://www.digi.com/support/productdetail?pid=3257)

The exact model would slightly affect range and power consumption, but it is safe to assume that any series 1 xbee would work with this application.

There are two parts, [the sender (on the Arduino)](https://github.com/SeniorDesign210/SensorPlatform/wiki/Sending-Data-(from-Arduino)) and the receiver (connected to a laptop/processing application). Each part has a S1 xbee radio connected via serial. 
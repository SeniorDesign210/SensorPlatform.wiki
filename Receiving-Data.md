## The Laptop Side

This is a guide on all the things I did to receive data from the sender module (the arduino) on a laptop.

You should definitely read the [sending data](https://github.com/SeniorDesign210/SensorPlatform/wiki/Sending-Data-(from-Arduino)) guide so that you know what information is coming in from the arduino.

Also, read up on API mode and frame structure from [digi's documentation on xbee](https://www.digi.com/resources/documentation/digidocs/PDFs/90000982.pdf). I'm going to assume you at least read the sending data documentation.


### Step 0, tooling

First thing you need to know is how to debug and set up the xbee. All of this should be in the user manual linked above but I'll highlight the most useful components here.

First off, [download XCTU](https://www.digi.com/products/xbee-rf-solutions/xctu-software/xctu). This is what lets you configure and monitor your XBee devices with a pretty interface. There's [a good guide from sparkfun on the basics of xbee use](https://learn.sparkfun.com/tutorials/exploring-xbees-and-xctu).

### Step 1, Establish Communication

For this we used an [xbee explorer](https://www.sparkfun.com/products/11812) to connect the xbee to a laptop over USB. Then, we used a programming language/environment called [Processing](https://processing.org/) to open up a serial channel to the xbee. Here's the setup code:

```java

void setup(){
  Serial xbee = new Serial(this,"/dev/cu.usbserial-DN02ZC6S",9600);
  xbee.buffer(128); // this is a buffer so for each event, this many bytes is read off
  xbee.clear(); //initialize the buffer to be empty
}
```

Let's go thru line by line.

```java
  Serial xbee = new Serial(this,"/dev/cu.usbserial-DN02ZC6S",9600);
```

Here we create a new Serial object called `xbee` and we initialize it using `this`, which is a java thing (don't really worry about that), `"/dev/cu.usbserial-DN02ZC6S"` which is the path to the serial file on my mac, and `9600`, which is the BAUD. Remember from the "Sending" guide that we set the BAUD to 9600 on the sender, so it should be matched here on the receiver. 

```java
  xbee.buffer(128);
```
This line says "read 128 bytes until calling a serialEvent". So this way, when we are in our serialEvent function later, we know that there will be 128 bytes available on the buffer.

```java
  xbee.clear(); //initialize the buffer to be empty
```

I'm not really sure if this is necessary, but if the xbee had anything left over on the buffer, clear it out when the program starts.

### Step 2, Receive data
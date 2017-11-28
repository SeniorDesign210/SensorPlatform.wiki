The platform uses a pair of XBee S1 radios made by digi to facilitate wireless communication. [https://www.digi.com/support/productdetail?pid=3257](https://www.digi.com/support/productdetail?pid=3257)

The exact model would slightly affect range and power consumption, but it is safe to assume that any series 1 xbee would work with this application.

There are two parts, the sender (on the Arduino) and the receiver (connected to a laptop/processing application). Each part has a S1 xbee radio connected via serial. 

## The Sender (Arduino Side)


### Configuration 

On the Arduino, the xbee is connected via an [xbee shield](https://www.sparkfun.com/products/12847). The xbee shield has a switch to control how the xbee is connected to the xbee. The switch is marked DLINE and UART. DLINE connects the RX/TX pins of the xbee to the digital pins 2 and 3 on the arduino. In DLINE mode, the arduino should communicate with the XBEE using the Software Serial library object, configuring it to use pins 2 and 3. Software Serial is considerably slower in communicating with the xbee than hardware serial. 

To enable hardware serial connection to the XBEE, first POWER OFF the arduino entirely, and move the switch from the DLINE position to the UART position. This connects the serial ports of the arduino directly to the xbee. Note that you cannot program the arduino while the switch is in the UART position, since the serial connection is re-routed to the xbee. You need to unplug the arduino, switch it to DLINE, plug it back in, upload, unplug, switch to UART, then power back on.

Hardware serial is faster because there is less CPU overhead required to route communication signals thru to the digital output pins 2 and 3. Use Hardware Serial when communicating with the xbee, this gives the maximum throughput.

Next let's talk about the BAUD rate for serial communication with the xbee. If it is too high, you'll fill up the hardware buffer in the xbee, and it won't be able to send signals quickly. I don't know what would happen if it is too low. I keep it set to 9600. Note that both the Sender and Receiver xbees need to use the same BAUD rate to be able to communicate. I found I was able to decrease the delay between transmitting packets down to ~5ms and still receive packets reliably. This is configured in the code with `#define PRINT_SPEED 5 // 5 ms between prints`. Print here really means "SEND over xbee". Note, however, that there is no print statement to communicate over xbee. I'll go into more detail to how the sender actually sends data.

To actually set up the arduino to use the xbee, you have to include the arduino xbee library. You can do that easily with the included library manager in the arduino IDE. Go to the context menu called sketch->include library...->Manage Libraries..., Type in `xbee` to the filter box, and download the [xbee-arduino library](https://github.com/andrewrapp/xbee-arduino). 

The setup is pretty simple, just a few lines:
```c
XBee xbee = XBee();

void setup() 
{
  Serial.begin(9600);
  xbee.setSerial(Serial);
  ...
}
```

This starts a serial line on the arduino at 9600 BAUD, and tells the xbee library object instance to use that serial line. On the arduion UNO, there is only one serial line, so the xbee is going to have exclusive control over it, but an arduino leonardo has two and might be better suited to debugging.

### Sending Data

In the loop you will find a large section code that has to do with sending data over the xbee.


```c
  xbee.readPacket();
  if (xbee.getResponse().isAvailable()) {
    if (xbee.getResponse().getApiId() == "TX_TRANSMIT_STATUS") {
      xbee.getResponse();
    }
  }
  
  if ((lastPrint + PRINT_SPEED) < millis())
  {
    ...
    else if(mode==1){ //send IMU data, using mode to switch between the different data points
        //this looks like a lot, but it really isn't. Find documentation on github about this.
        uint8_t payload[37];
        float gx = imu.calcGyro(imu.gx);
        float gy = imu.calcGyro(imu.gy);
        float gz = imu.calcGyro(imu.gz);
        byte *b_gx = (byte *)&gx;
        byte *b_gy = (byte *)&gy;
        byte *b_gz = (byte *)&gz;
        float ax = imu.calcAccel(imu.ax);
        float ay = imu.calcAccel(imu.ay);
        float az = imu.calcAccel(imu.az);
        byte *b_ax = (byte *)&ax;
        byte *b_ay = (byte *)&ay;
        byte *b_az = (byte *)&az;
        float mx = imu.calcMag(imu.mx);
        float my = imu.calcMag(imu.my);
        float mz = imu.calcMag(imu.mz);
        byte *b_mx = (byte *)&mx;
        byte *b_my = (byte *)&my;
        byte *b_mz = (byte *)&mz;
        payload[0] = 'I';
        payload[1] = b_gx[0];
        payload[2] = b_gx[1];
        payload[3] = b_gx[2];
        payload[4] = b_gx[3];
        payload[5] = b_gy[0];
        ...
        payload[36] = b_mz[3];
        
        Tx16Request tx = Tx16Request(0x0000, payload, sizeof(payload));

        xbee.send(tx);
    }
    
    lastPrint = millis(); // Update lastPrint time
  }
```

I've snipped a lot of the redundant code (using ...'s). I'm going to leave the redundant code in the actual system, since it makes it easier than a for loop to see what is going on when looking at the code , but I'll omit it here for human-readability.

So basically, this is can be broken down into 4 parts.

1. Read anything and everything from the xbee
2. Read the sensor data
3. Re-arrange sensor data into an array of bytes
4. Send packet with that array of bytes

Let's go thru part-by-part

#### 1. Reading data from the XBEE


This section is really just a precaution to try to squeeze out as much speed from the xbee as possible. It may or may not even be necessary, but I should explain it anyway.

XBees are transceiver devices, which means they can all both send and receive. So the hardware has an inbuffer and an outbuffer. If either of these is full, the device will slow down because it has to force data off of these buffers and that process is slow. So the first part is here to make sure the incoming buffer is always empty. Let's look at the code.

```c
  xbee.readPacket();
  if (xbee.getResponse().isAvailable()) {
    if (xbee.getResponse().getApiId() == "TX_TRANSMIT_STATUS") {
      xbee.getResponse();
    }
  }
```

First thing to notice is that this is at the root of the `loop` function, so that it will happen no matter what, at every clock cycle on the arduino.

```c
xbee.readPacket();
```
First thing is to read a packet off. This is the command that actually clears the hardware buffer on the xbee and brings data into the local memory space on the arduino so it can be worked with.

```c
if(xbee.getResponse().isAvailable())
```
This just says, "Hey, did you actually get any data off the buffer?" so that the next set of functions don't try to access empty memory.
```c
if(xbee.getResponse().getApiId()=="TX_TRANSMIT_STATUS"){
  xbee.getResponse();
}
```
First off, I guess this needs an explanation of how "API mode" works on the xbees. I did a lot of staring at the XCTU console to figure this stuff out. API stands for Application Programming Interface and in context of the xbee, this let's us communicate wirelessly by a set of standards that expand reliability and functionality. One quirk or feature of API mode is a sort-of TCP handshake, where when an xbee TRANSMITS a packet, it will also RECEIVE information about the status of that transmitted packet. The thing is, I think the receive is handled internally, the xbee tells itself whether the packet was received or not based on the result of the TCP handshake. If you're confused, you should learn about TCP and more about networking on the whole. [https://en.m.wikipedia.org/wiki/Transmission_Control_Protocol](https://en.m.wikipedia.org/wiki/Transmission_Control_Protocol).

So, this code basically checks to see if the incoming response is of type TX_TRANSMIT_STATUS, which it always will be since this arduino is just constantly TX, and never receiving. I guess, if the arduino did receive something, the incoming buffer might fill up since xbee.getResponse() is not called for anything other than TX_TRANSMIT_STATUS packets, but I'm really not sure. You can read more about API mode and xbee stuff from digi, the manufacturers of the xbees. Documentation is your friend! [http://docs.digi.com/display/RFKitsCommon/XBee+API+mode](http://docs.digi.com/display/RFKitsCommon/XBee+API+mode)


Honestly, I'm not really sure if the last three lines are necessary. It might be possible that the entire incoming buffer is cleared with the first line of this section(`xbee.readPacket()`), but I don't know and it is better to be safe than sorry I guess.

#### 2. Reading data from the sensors

This part is kinda short. The relevant lines are as follows.

```c
if ((lastPrint + PRINT_SPEED) < millis())
  {
    ...
    else if(mode==1){ //send IMU data, using mode to switch between the different data points
        float gx = imu.calcGyro(imu.gx);
        float gy = imu.calcGyro(imu.gy);
        float gz = imu.calcGyro(imu.gz);
        float ax = imu.calcAccel(imu.ax);
        float ay = imu.calcAccel(imu.ay);
        float az = imu.calcAccel(imu.az);
        float mx = imu.calcMag(imu.mx);
        float my = imu.calcMag(imu.my);
        float mz = imu.calcMag(imu.mz);
    }
    
    lastPrint = millis(); // Update lastPrint time
  }
```
so first off is the if statement at the top:

```c
if ((lastPrint + PRINT_SPEED) < millis())
```
What this does is just say "run this every PRINT_SPEED seconds". The word "Print" might be a little wrong here, but it is left over from the code this was made from, and it kinda works. 
```c
    else if(mode==1){ //send IMU data, using mode to switch between the different data points
```
Here we use a `mode` variable just so that we can switch between what sensor data we are taking. For this purpose I have `mode==1` to be the IMU mode. When we want to switch modes, we just set the desired "next mode" after doing all of the stuff for that mode. So if we wanted to jump from mode 1 to mode 2, it would look something like
```c
if(mode==1){
  //do some mode1 stuff
  mode=2;
}
if(mode==2){
  //do mode 2 stuff
  mode=1;
}
```
So this let's us switch between two different modes, and take readings from two different sensors easily and cleanly.

```c
        float gx = imu.calcGyro(imu.gx);
        float gy = imu.calcGyro(imu.gy);
        float gz = imu.calcGyro(imu.gz);
        float ax = imu.calcAccel(imu.ax);
        float ay = imu.calcAccel(imu.ay);
        float az = imu.calcAccel(imu.az);
        float mx = imu.calcMag(imu.mx);
        float my = imu.calcMag(imu.my);
        float mz = imu.calcMag(imu.mz);
```
This is the start of the really long part. Here we are literally just assigning each of the variables to the calculated value of the sensor. So now we have the gyro x,y,z, acceleration x y and z, and magnetometer x, y, z. The thing to note is that these values are floating point values, which are [4 bytes large on arduino](https://www.arduino.cc/reference/en/language/variables/data-types/float/).

#### 3. Re-arrange sensor data into an array of bytes

So there is an issue with having a 4 bytes data type: the xbee can only send one byte at a time. So, we need to break up the 4 bytes of the floats into the individual bytes.

```c
        byte *b_gx = (byte *)&gx;
        byte *b_gy = (byte *)&gy;
        byte *b_gz = (byte *)&gz;
        ....
```
Enter.... POINTERS. You should know what pointers are, please. [Here's a great but weird video that my teacher showed us that helped me understand pointers](https://www.youtube.com/watch?v=i49_SNt4yfk).

So basically what we are saying here is that `b_gx` is going to be an array of bytes, and that it is equal to the byte point cast of the reference to gx. So Idk that's a lot of words but basically b_gx is an array of the bytes of the float gx. And we do this for every floating point sensor value. Now we can build and send the data packet over the xbee.

#### 4. Send packet with an array of bytes

So now we have a bunch of small byte arrays, but they need to be put into one single large byte array. I do this a dumb way just because it is easier to see what is going on and doesn't require any cleverness. [Also, it is actually faster to do it this way in C.](https://en.wikipedia.org/wiki/Loop_unrolling)

```c
        ....
        payload[0] = 'I';
        payload[1] = b_gx[0];
        payload[2] = b_gx[1];
        payload[3] = b_gx[2];
        payload[4] = b_gx[3];
        payload[5] = b_gy[0];
        payload[6] = b_gy[1];
        payload[7] = b_gy[2];
        payload[8] = b_gy[3];
        payload[9] = b_gz[0];
        payload[10] = b_gz[1];
        payload[11] = b_gz[2];
        payload[12] = b_gz[3];
        ....
```
Notice the FIRST line of populating this payload array is a single character, 'I'. This is important because we can read that on the receiver side and know that the following set of bytes is going to be related to IMU data. 

So now I have a really big array called payload (37 bytes for the IMU data). 37 bytes because 9*4=36+1=37. We need to individually put every byte from every float into the contiguous payload array. It is pretty straight-forward to look at, I think.

Now at the very end there is two lines:
```c

        Tx16Request tx = Tx16Request(0x0000, payload, sizeof(payload));

        xbee.send(tx);
```

Tx16Request is a data type provided by the xbee library that says "we are going to send a packet to another device, addressed by its 16-bit virtual address". You can read more about the different Request types in the digi docs that I've linked to somewhere above. The function `Tx16Request` creates a new instance of the Tx16Request class, and it takes three arguments, the address we want to send to (by default all xbee modules are configured with virtual address 0x0000), the payload (which we just populated), and the length of the payload, which is easier to specify dynamically with sizeof(payload).

Finally, call the simple `xbee.send(tx)` function and pass in that new tx request object and the library will pass it along to the radio.

So, yeah! Now we have sent data with the xbee.
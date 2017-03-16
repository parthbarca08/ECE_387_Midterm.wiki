# Gyroscope/Accelerometer Controlled Piezo Electric Speaker

## Intro

My project is a gyroscope/accelerometer controlled piezo electric speaker. What that is, is a multi-directional variable tilt controlled speaker that emits a certain frequency determined by the angle of tilt normal to the plane. This project is mainly a stepping stone for my other two major projects this semester. The main purpose for me to make this project was to become familiar with using the library that came with the MPU-9250 Inertial Mass Unit(IMU). While sorting through the almost unreadable data I was able to find some correlation in how the movement of the IMU corresponds to the raw data values that I receive. This is where the initial birth of the midterm happened. Throughout the span of the midterm I focused my attention on the raw gyroscope and accelerometer data.

## Chip: SparkFun MPU-9250
![MPU-9250](https://cdn.sparkfun.com//assets/parts/1/1/3/0/6/13762-00a.jpg)

So, for my project I used the SparkFun IMU Breakout - MPU-9250. This is a fairly priced chip(~$15.00 + s&h) packed with a ton of functionality. This is a 9DoF chip, which essentially means that it is packed with 3, 3-axis chips within one single chip! The 3, 3-axis chips are:
1) 3-axis Gyroscope
2) 3-axis Accelerometer
3) 3-axis Magnetometer
All of these chips have their own scale and own interpretation method. In my projects, I only intend on using the gyroscope and the accelerometer. 

## Hook-Up
![BreadBoard Hook-up](https://cdn.sparkfun.com/assets/learn_tutorials/5/5/0/inBreadboard.jpg)

This is a sample of how the IMU is hooked up. The 4 main pins that pertain to my project are hooked up to the arduino as shown in the graphic. The 4 main pins are GND which is ground, VDD which is power (3.3V), SDA which is I2C serial data, SCL which is the I2C serial clock and also functions as the SPI serial port clock.  
## How Does It Work?
My project works on the fact of tilt and motion. If the chip is tilted to one direction, the speaker will buzz half of the array of frequency from 120-1500Hz. The spectrum is from end to end, meaning that if the chip is tilted completely form left all the way to the right the full spectrum of the frequency will play. 

#### Code Run Through:
The main "initializer" for my chip is:
`myIMU.calibrateMPU9250(myIMU.gyroBias, myIMU.accelBias);` This line of code does a lot in terms of setting up the proper orientation and making sure that the values are representative of the IMU's current orientation.

Getting into the Void() loop:

``` myIMU.readAccelData(myIMU.accelCount);  // Read the x/y/z adc values
    myIMU.getAres();
	myIMU.ax = myIMU.accelCount[0]; // using raw values w/o converting to g's 
	myIMU.ay = myIMU.accelCount[1];
	myIMU.az = myIMU.accelCount[2];
	//----------------------------------//
	myIMU.readGyroData(myIMU.gyroCount);  // Read the x/y/z adc values
    myIMU.getGres();
	myIMU.gx = myIMU.gyroCount[0]; // using raw values w/o converting to degrees per sec
	myIMU.gy = myIMU.gyroCount[1];
	myIMU.gz = myIMU.gyroCount[2]; 
```
This block of code is the heartbeat of my project, this is how I obtain the raw data values and utilize them for my projects! What happens here is that the arduino processes the analog data received from the IMU and converts it to a digital format. 

Now for the sound...

```
/* map(value, fromLow, fromHigh, toLow, toHigh)
*  The map() function re-maps a number from one range to another. That is, a value of fromLow 
*  would get mapped to toLow, a value of fromHigh to toHigh, values in-between to values in-between, etc.
*/ 
  val = map(myIMU.ax, -20000, 20000, 120, 1500);
  prevVal = map(myIMU.ay, -20000, 20000, 120, 1500);
  if (myIMU.gy <= -9000 || myIMU.gy >= 9000)
   {
     /* tone(pin, frequency, duration)
     * I am utilizing the tone() function to output a frequency range of 120-1500Hz that is mapped from 
     * the map() function.... map(lowAccelerometer, highAccelerometer, lowFrequency, highFrequency);
     */
     tone(8, val, 500);
   }
  else if(myIMU.gx <= -9000 || myIMU.gx >= 9000)
   {
     tone(8, prevVal, 500);
   }
```
This is the main part of my project. I utilized two key Arduino function map() and tone(). The map() function allows me to utilize two main points of data, first is the range of the data from the IMU and second is the range of frequency that I want to output. The tone() function allows me to set the pin I want the data to be used as output as well as being able to use the map() function for the frequency range!

## Features/Libraries

### SPI.h
SPI is a 4-wire synchronous serial interface that uses two control lines and two data lines. The MPU-9250
always operates as a Slave device during standard Master-Slave SPI operation.

With respect to the Master, the Serial Clock output (SCLK), the Serial Data Output (SDO) and the Serial
Data Input (SDI) are shared among the Slave devices. Each SPI slave device requires its own Chip Select
(CS) line from the master. 

### MPU9250.h
This library has all of the functionality to control the IMU. The MPU-9250 chip is an I2C sensor which means that it has a two-wire interface comprised of the signals serial data (SDA) and serial clock (SCL). The MPU-9250 always operates as a slave device when communicating to the system processor, which thus
acts as the master.

### Wire.h
This library allows you to communicate with I2C / TWI devices. On the Arduino boards with the R3 layout (1.0 pinout), the SDA (data line) and SCL (clock line) are on the pin headers close to the AREF pin.

### pitches.h
This library contains the public constants for the values of each note, i.e NOTE C6. They are saved in the format of '#define NOTE_C6  1047'

## Final Thoughts.
Here is a video demonstrating the midterm project.
[![Video](https://xiaomininja.com/wp-content/uploads/2016/05/Top-6-video-player-for-ultimate-pleasure-on-Xiaomi-device.jpg)](https://www.youtube.com/watch?v=02zum9PkErY)

Overall I learned how to integrate a 9DoF IMU with an Arduino and utilize the raw data to control a piezo electric speaker. The key items that I learned from this midterm will help me immensely on both my personal final project as well as my group project, of which both are heavily reliant on the successful operation of the IMU! 
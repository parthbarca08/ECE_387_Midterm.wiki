# Gyroscope/Accelerometer Controlled Piezo Electric Speaker

## Intro

My project is a gyroscope/accelerometer controlled piezo electric speaker. What that is, is a multi-directional variable tilt controlled speaker that emits a certain frequency determined by the angle of tilt normal to the plane. This project is mainly a stepping stone for my other two major projects this semester. The main purpose for me to make this project was to become familiar with using the library that came with the MPU-9250 Inertial Mass Unit(IMU). Sorting through the almost unreadable data I was able to find some correlation in how the movement of the IMU corresponds to the raw data values that I receive. 

## Chip: SparkFun MPU-9250
![MPU-9250](https://cdn.sparkfun.com//assets/parts/1/1/3/0/6/13762-00a.jpg)

So, for my project I used the SparkFun IMU Breakout - MPU-9250. This is a fairly priced chip(~$15.00 + s&h) packed with a ton of functionality. This is a 9DoF chip, which essentially means that it is packed with 3, 3-axis chips within one single chip! The 3, 3-axis chips are:
1) 3-axis Gyroscope
2) 3-axis Accelerometer
3) 3-axis Magnetometer
All of these chips have their own scale and own interpretation method. In my projects, I only intend on using the gyroscope and the accelerometer. 

## How Does It Work?
![Schematic](https://drive.google.com/file/d/0B3hO6R9tM3KaX1dYOVgwUy10LTg/view?usp=sharing)
## Breakdown Of Code...

## Final Thoughts.
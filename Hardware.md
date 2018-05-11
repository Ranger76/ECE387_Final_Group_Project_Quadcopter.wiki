# Control Glove
![](https://i.imgur.com/IfzOPEw.jpg)
## Flex Sensors
These flex sensors function as varying resistors, changing value when flexed by certain amounts in one direction. These flex sensors were mounted onto the fingers of the control gloves, to be used as controls for the quadcopter. In the prototype glove model, each finger can individually control the speed of the different motors of the quadcopter, and shutdown the quadcopter entirely.

![](https://i.imgur.com/6KKZxqp.jpg)
## Arduino Uno
The Arduino UNO is connected with the gloves and takes in all the resistance measurements from the Flex sensors with its own circuit, and outputs data to the Master HC-05 bluetooth module. It remains mounted on the wrist of the user.

![](https://camo.githubusercontent.com/84563dc257019016f2e533b01c3d8c5f26c7d30b/68747470733a2f2f7777772e6d6f757365722e636f6d2f696d616765732f61646166727569742f6c72672f323837375f53504c2e6a7067)
## Bluetooth Module HC-05 (Master)
This HC-05 Bluetooth module transmits data from the glove Arduino Uno to the slave HC-05 module on the quadcopter.

![](https://camo.githubusercontent.com/c47957d1c4d301c7dc37c2f2985d782b74c67a80/687474703a2f2f7777772e726f626f74697374616e2e636f6d2f686330362d73657269616c2d706f72742d626c7565746f6f74682d6d6f64756c652d31323532362d38322d422e6a7067)

# Quadcopter
![](https://i.imgur.com/tzdopBE.jpg)
## Chassis
This Chassis provides a lightweight framework for the quadcopter.

![](https://i.imgur.com/h1zhvur.jpg)
![](https://images-na.ssl-images-amazon.com/images/I/71YCNa7JqKL._SL1000_.jpg)
## Blades
![](https://m.media-amazon.com/images/S/aplus-seller-content-images-us-east-1/ATVPDKIKX0DER/ABHM9R5FW478J/B00YACIDNU/dMn5q8PtT8G5._UX300_TTW__.jpg)
## Motors
The motors used were the LHI MT2204 2300KV brushless motors. The motors were individually paired with an ESC that determines the rotational speed of the motors. 

![](https://ae01.alicdn.com/kf/HTB1oEisQVXXXXXAXVXXq6xXFXXXq/4X-LHI-MT2204-2300KV-Motor-F-Mini-Multirotor-Quadcopter-Multirotor-Dron-drone-quadrocopter-quadcopter.jpg_640x640.jpg)
## ESC
An electronic speed control or ESC is an electronic circuit that controls and regulates the speed of an electric motor. It may also provide reversing of the motor and dynamic braking. There are four ESCs, each directly connected to a motor on the quadcopter. The particular ESCs used were the Simonk 12A ESCs. The ESCs takes WPM signal to determine the appropriate current to send to the brushless motors. The ESCs were powered with a high discharge LiHV battery.

![](https://des.gbtcdn.com/uploads/pdm-desc-pic/Electronic/image/2016/02/19/1455865935276015.jpg)
## Battery
Located in the core of the chassis, this LiHV battery (Note: a variant of the LiPo battery) powers all the motors and ESCs for the quadcopter.

Specification: 3000mAh
11.1V

![](https://hobbyking.com/media/catalog/product/cache/1/image/565x414/9df78eab33525d08d6e5fb8d27136e95/legacy/catalog/63534_1__8.jpg)
## Arduino Uno
An Arduino Uno was chosen to serve as the brain of the Quadcopter, and outputs PWM signal to the ESCs to control the motor speed It also provides a common ground for everything on the quadcopter. The Arduino Uno was chosen due to its light weight, familiarity with the coding, and ability to respond moderately quickly for a looping task with only 5V input. The Uno connected with the quadcopter receives input from the HC-05 Bluetooth Module.

![](https://camo.githubusercontent.com/84563dc257019016f2e533b01c3d8c5f26c7d30b/68747470733a2f2f7777772e6d6f757365722e636f6d2f696d616765732f61646166727569742f6c72672f323837375f53504c2e6a7067)
## Bluetooth Module HC-05 (Slave)
This HC-05 bluetooth module is configured in the Slave mode. It received the data from the master Arduino's HC-05 connected with the glove and passes it onto the brain of the quadcopter.

![](https://camo.githubusercontent.com/c47957d1c4d301c7dc37c2f2985d782b74c67a80/687474703a2f2f7777772e726f626f74697374616e2e636f6d2f686330362d73657269616c2d706f72742d626c7565746f6f74682d6d6f64756c652d31323532362d38322d422e6a7067)
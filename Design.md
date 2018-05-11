**Circuit Schematic**

Essentially, the design of the system is to use the Arduino UNO board input pins to read the voltage across the flex sensor as the flex sensor is bent to various angles. The value read will then be used to determine the appropriate signals to the be sent to the quadcopter via Bluetooth. The signals registered on the Arduino UNO board on the quadcopter via Bluetooth will then be used to determine the appropriate speed of the brushless motors.

Note: The standard servo library and functions on the Arduino Library was used to varied the speed of the brushless motor.

**Flex Sensor/Bluetooth (Glove) Module**

The 6 flex sensors on the glove module were connected to 33 kOhms resistors in a simple series connection setup. The 5V Vcc on the Arduino UNO is connected to the further end of the 33 kOhms resistors and the ground on the Arduino UNO board is connected to the further end of the flex sensors. Utilizing the simple voltage division between 2 resistors in series and the variable resistance of the flex sensors, the voltage at the shared node between the 33 kOhms resistors and the flex sensors can varied through flexing of the sensors. The voltage at the shared node can be read via the input pins on the Arduino (i.e. pins A0 to A5).

The Bluetooth chip is powered through connecting the Bluetooth Vcc and ground to the Arduino UNO board 5v Vcc and ground. The output pins 2 and 3 on the Arduino UNO board was used as the Tx and Rx (i.e. Tx = 2, Rx = 3). This master Bluetooth is used to send programmed signals to the slave Bluetooth on the quadcopter according to the values read at the Arduino UNO board input pins from the flex sensors.

![](https://github.com/Ranger76/ECE387_Final_Group_Project_Quadcopter/blob/master/Fritzing_Schematic/Flex_Sensor_Bluetooth_Glove_Module.JPG?raw=true)

**Brushless Motor/Bluetooth Module**

The brushless motor-Bluetooth module embedded on the quadcopter frame was also successfully developed. The slave Bluetooth on the quadcopter is connected to another Arduino, which registers the signal sent to the slave Bluetooth. According to the signal received by the slave Bluetooth, the speed was successfully altered. Moreover, we managed to generate enough thrust to have the quadcopter lift off the ground.

A 3s LiHV battery is placed in the quadcopter frame and wired to all four ESCs to supply the ESCs with power. The slave Bluetooth on the quadcopter is connected to another Arduino, which registers the signal sent to the slave Bluetooth. PWM signals is then from the Arduino

![](https://github.com/Ranger76/ECE387_Final_Group_Project_Quadcopter/blob/master/Fritzing_Schematic/QuadCopter_Motor_ESC_BLUETOOTH_bb.png?raw=true)



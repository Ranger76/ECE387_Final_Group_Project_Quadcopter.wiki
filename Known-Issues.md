**Known Issues**

The known issues we have so far are as follows:

* The gloves can not be take off and on easily.

* The connections on both modules can get loose and leads to false readings of user inputs and unintended commands being sent to the ESCs. 

* There is no PID (Proportional-Integral-Derivative) controller implemented; thus, there is no means for the quadcopter to balance itself. Therefore, it is not recommended that the quadcopter be operated without being mounted to the ground as it may hurt someone accidentally.

Possible Solutions:

* We may have to use different gloves and find better means to attach the flex sensors to the glove.

* Re-soldering for better connection to fix the issues with false readings of user inputs and unintended commands being sent to the ESCs.

* Implemant a PID controller so that the quadcopter can balance itself.
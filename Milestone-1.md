## Requirements - Milestone 1 (Car Functionalities)

**Functional Requirements**
* The car should have the ability to drive forward and backwards.
* The car should have the ability to turn left and right.
* The car should be able to move at the chosen speed.

**Non-Functional Requirements**
* The car should not go past a certain limit of speed due to security reasons.
* The The maintainability of the car should high in order to decrease the usage cost.

##What has been done and why?##
Because our target customers are hospitals. We have intended for the purposes for the car to be mainly used in the hospital & medical industry. The reason for this is to lessen the spreading of the current ongoing pandemic. Hence when we implemented the functionalities of the car we only considered those usage scenarios. The car has a set of very basic functions that makes a car and the reason for this is because we believed it was unnecessary to include them in a delivery remote controlled vehicle.

* The car features the very basic mechanisms that builds a standard car. 
  * Main functionalities such as driving forward/backwards and turning the car in either of the two directions, left and right.
  * There is also an extra feature that will help in preventing the car getting damaged in any accidents, namely crashing onto an obstacle. The car will automatically detect if there's any object in it's path and it will automatically push the breaks and cease any actions in the obstacle's directions. If you tried to move forward with an obstacle in-front it will not accept the command, and vice versa. 
* The car features an incrementing system which will increment the speed. In the car we have made a stimulation for every 10% equals roughly to a 'gear state'. Basically the car starts of at neutralized position and when first moving the car will enter it's first gear and then the higher the 'gear state' the faster the car will go. Thus the user can move the vehicle at the chosen speed
  * By using the speed limiter inside the app we can set a cap to the maximum gear the car will use. This is our safety precaution that the staff can edit as they see fit. 
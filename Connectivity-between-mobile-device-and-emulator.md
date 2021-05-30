## Requirements

**Functional Requirements:**
* The application shall be connected to the smartcar via an MQTT broker.
* The system shall allow the user to control the smartcar with the application.
* The application shall show the smartcars live video feed.

**Non-Functional Requirements:**
* Connecting the application to the smartcar should be as easy as possible.
* The smartcar controls should be manageable with the application.

## What has been done and why?

Our customers are going to be hospital staff, which means that some (or most) of them might not be familiar with mobile devices and applications. We took this into consideration and decided to make the application very simple and easy to use. That is why users do not need to perform many steps in order to achieve what they want, the system performs most of them automatically.

* The mobile application allows users to choose different MQTT topics in the control page to connect. 
  * When a user opens the control page, they will be able to choose different MQTT topics in order to control different cars. 
  * For example, a hospital staff might need to control a specific smartcar because other cars might be already in use. In this case, the only thing they need to do is to connect to the respective MQTT topic from the control page, this will allow them to control the smartcar they want to.
* The mobile application is broadcasting the video feed from the smartcar on the control page.
  * This makes it easier for users to control the car, since it allows them to see what's around the car.
  * For example, when a hospital staff is controlling the car and delivering pills, they can use the video feed on the control page in order to see if there are obstacles on the way or if they reached the destination.
  * Users do not need to do anything extra to turn this function on, it automatically turns on with the smartcar.
* Mobile application uses a drawer menu for navigation,
  * This improves the applications quality by making the navigation between pages simpler.
  
  



## Requirements - Milestone 2 & 3

**Functional Requirements:**
* The application shall be connected to an MQTT broker.
* The smartcar shall be connected to an MQTT broker.
* The system shall allow the user to control the smartcar with the application.
* The application shall show the smartcars live video feed.

**Non-Functional Requirements:**
* Connecting the application to the smartcar should be as easy as possible.
* The smartcar controls should be manageable with the application.

## What has been done and why?

Our customers are going to be hospital staff, which means that some (or most) of them might not be familiar with mobile devices and applications. We took this into consideration and decided to make the application very simple and easy to use. That is why users do not need to perform many steps in order to achieve what they want, the system performs most of them automatically.

* The mobile application connects to an MQTT broker automatically when user opens the control page. 
  * We chose to automatically connect the application to the broker in order to reduce the steps users need to perform to be able to control the car.
  * When user opens the control page, the application will connect to the broker in a few seconds. The only thing user needs to do is to use buttons on the page to control the car.
* The mobile application is broadcasting the video feed from the smartcar on the control page.
  * This makes it easier for users to control the car, since it allows them to see what's around the car.
  * For example, when a hospital staff is controlling the car and delivering pills, they can use the video feed on the control page in order to see if there are obstacles on the way or if they reached the destination.
  * Users do not need to do anything extra to turn this function on, it automatically turns on with the smartcar.
* Mobile application uses a drawer menu for navigation,
  * This improves the applications quality by making the navigation between pages simpler.
  
  



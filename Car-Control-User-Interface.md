# Car Control User Interface

## The Car Control User Interface

As soon as u access the Car Control UI the app is programmed to automatically connect to the broker that the car is also connected to. If there's no connection the camera will not display an image and you will get an error message letting you know connection failed. However if you successfully connect you will be given a pop up message telling you that you've successfully connected to the MQTT. But this does not necessarily mean the car is connected. Once the car has been connected to the app, the app will then display the camera footage.

The UI looks like this:

![](https://cdn.discordapp.com/attachments/751348077692059740/848608668479389746/unknown.png)

## Control Pad
To control and drive the car we will be using the control pad:

![](https://cdn.discordapp.com/attachments/751348077692059740/848613148269608980/unknown.png)

### The four navigation buttons highlighted in red:
* 🔼/🔽  : Forward/Reverse buttons.
  * Pressing 🔼 will make the car drive forward at 10% speed. Pressing the button more than once will increment the speed to a max of 10 levels based on the speed limiter.
  * Pressing 🔽 will make the car drive backwards at 10% speed. Pressing the button more than once will increment the speed to a max of 10 levels based on the speed limiter.
* ◀️/▶️   : Left/Right buttons.
  * Pressing ◀️ will make the car start turning left. Pressing the button more than once will make the turning more aggressive based on incrementing. There are 10 levels.
  * Pressing ▶️ will make the car start turning right. Pressing the button more than once will make the turning more aggressive based on incrementing. There are 10 levels.

### The three smaller buttons with symbols highlighted in orange:
* The ✖️ symbol will break the throttle and stop the car.
* The two ➖ symbols underneath the Left/Right buttons will neutralize the steering angle.

## Speed & Angle Meter

![](https://cdn.discordapp.com/attachments/751348077692059740/848614876036333588/Yes.png)

### The speed display, highlighted in red:
* Will display the speed of the car. The value displayed is based on maximum throttle of the car motor.

### The steering angle display, highlighted in green:
* Will display the steering angle of the car. The value displayed is the level of angle the car is turning and it will go up to 10.

## Speed Limiter Editor

![](https://cdn.discordapp.com/attachments/751348077692059740/848620298375004190/unknown.png)

### Getting access to the Speed Limiter Editor window

![](https://cdn.discordapp.com/attachments/751348077692059740/848621206671720458/unknown.png)
* By pressing the icon of the Speed Meter a pop up window will appear where the user can edit and change the speed limit of the car for both forward and reverse directions.

## Orientation Changing Button

![](https://cdn.discordapp.com/attachments/751348077692059740/848615896851021854/unknown.png)

### The button highlighted in red:
* If you click on the button you will change the orientation of the screen between portrait and landscape.

### The window in portrait:

![](https://cdn.discordapp.com/attachments/751348077692059740/848608668479389746/unknown.png)

### The window in landscape:

![](https://cdn.discordapp.com/attachments/751348077692059740/848617066684350504/unknown.png)

**note:** The reason why we added it as a button instead of an automatic sensor is because it could be a bit problematic if the screen changes erratically due to the orientation of the device being changed. So we made a solution where the screen's orientation is based on the click of a button rather than automatic sensing from the device's orientation.

## Power ON & OFF Button and Indicator

![](https://cdn.discordapp.com/attachments/751348077692059740/848617591190847498/unknown.png)

### The Power Buttons
* Right next to the forward button we can find the power buttons. Pressing respective button will either turn on(green) or off(red).

### The Indicator:

![](https://cdn.discordapp.com/attachments/751348077692059740/848618258948554773/unknown.png)
![](https://cdn.discordapp.com/attachments/751348077692059740/848618296500420618/unknown.png)

* In the top right corner there's a power indicator that will show the user if the car is currently on or off based on color. Green for ON. Red for OFF.
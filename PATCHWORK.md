<h1> PATCHWORK </h1>

<b>SENSORS : </b> 

To Detect Movement : 

* MOTION SENSOR
* KEYBOARD SENSOR (Keylogger)
* MOUSE SENSOR (Keylogger)

To Detect User Busy : 

* KEYBOARD SENSOR (Keylogger)
* MOUSE SENSOR (Keylogger) 

All the above sensor values are published by Mosquitto via PatchWork. 

<b>FILES </b> 

* Motion.json
* Keyboard_Mouse_Prediction.json

We have Subscriber which subscribes to all above values from Patchwork and sends updates into Value Database (SQLite)

We then use these values to read in JavaFBP and send it to the User Interface.
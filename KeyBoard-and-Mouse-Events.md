<h1>KEYBOARD AND MOUSE EVENTS</h1>

Basically, we need to record the user's Keyboard and mouse events to track his status. So we searched many ways to do that and came across KEYLOGGER.

<h2>WHAT IS KEYLOGGER ?</h2> 
 A keylogger is used to monitor the keyboard and mouse through the operating system. For more information, please visit : [KEYLOGGER - Wikipedia](http://de.wikipedia.org/wiki/Keylogger)<br><br>

Firstly, we started with python to code the keylogger. But python uses platform dependent codes to operate on the OS. Thus, we had 3 different codes for **Windows, Mac, Linux.**<br><br>

Then, we came across java JNativeHook library which serves the purpose.<br>

<h3>Advantages</h3> 

* Records Keyboard, Mouse clicks, Mouse wheel, Mouse Movememt <br>
* Platform Independant <br>

<h2>HOW DO WE USE THIS EVENTS INFORMATION ?</h2> 

* We store the counts of total keyboard press and mouse clicks every minute into the database.<br>
* Now we predict based on the information stored.<br><br>

At present, we use **KNN algorithm** to predict the counts.<br><br>

For Example,<br>
* Today's Date : 15/12/2014 (DD/MM/YYYY)<br>
* Current Time : 9:00 am<br><br>

Now, our event counts are stored into database every minute. From 9:00 - 9:15 we get the counts - This is called **Actual Count**.<br><br>

We get the counts of 9:00 - 9:15 from the previous days databases (2-3 weeks max) - This is called **Predict Counts**.<br><br>

Compare Actual and Predict, based on result we say if user is **BUSY** or not.



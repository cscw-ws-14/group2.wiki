<h2> IN OUT  PART</h2>

All values are read from the Motion, Keyboard, Mouse sensor.

    * Motion - If there is movement inside room - then,IN
    * Keyboard - If there was a key press - then,IN
    * Mouse - If there was a movement in mouse - then,IN

<h3>THE FLOW</h3>

![](https://github.com/cscw-ws-14/group2/blob/master/UPDATED_FLOWS/InOutComponent.png)

* The **BROADCAST** component broadcasts the decision to all the READ INPUT component connect to it.
* The **READ INPUT** component reads the input values from all the sensors. In our case, Motion, Keyboard, Mouse.
* It then sends the values to the **RECEIVER** component, which in turn sends it to the CHECK IN/OUT component.
* The **CHECK IN/OUT** component checks the inputs, sends the output to the DECIDER.
* If, InOut status is IN, the DECIDER sends a signal to Broadcast component.
* If, InOut status is OUT, the DECIDER sends "OUT" to the Display.

[BACK](https://github.com/cscw-ws-14/group2/wiki/Updated-FBP-Flow)

[NEXT](https://github.com/cscw-ws-14/group2/wiki/In-Busy-Part)
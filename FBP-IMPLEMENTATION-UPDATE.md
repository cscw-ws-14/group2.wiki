<h1> FBP IMPLEMENTATION UPDATE </h1>

All the Display Components are connected to a Mosquitto publisher. The Mosquitto publishes the decision of each user, whether, "IN" or "OUT" or "BUSY". The node red MQTT Input node subscribes the decision for each user and sends it to the <b>WEB SOCKET</b>.

<h2> THE FLOW </h2>

<h3> PRE SENSOR PART </h3>

<h3> IN OUT PART </h3>

<h3> IN BUSY PART </h3>


<b>SMALL UPDATE ON CHECK OFFICE TIME COMPONENT : </b> 

The German time zone is GMT + 1 hour. The time is updated , as it was done as GMT before. 



  
<h1> KEYLOGGER UPDATE </h1>

Last Time, We had implemented storing the keyboard events and Predicting the User's Status.

Now, We had implemented storing the mouse events and Predicting the User's Status.

The following are the Columns used in the database. (SQLite)

<b>Database Name</b> : Keyboard Mouse Events 

<b>Table 1</b> : Store Events

<b>Column 1</b> : Start Time<br>
<b>Column 2</b> : Keyboard Count<br>
<b>Column 3</b> : Mouse Count<br>

HOW START TIME IS STORED ? 

Every Day, has 1440 mins. The keyboard and mouse counts are stored every one minute. So, in total there are 1440 rows. 


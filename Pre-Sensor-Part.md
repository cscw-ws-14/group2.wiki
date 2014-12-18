<h2>PRE SENSOR PART</h2>

The name pre sensor part is given to explain the flow which takes takes place before the sensor values are read and used. 

* We need to know if the current day is **"WORKING"** or **"HOLIDAY"**. So we have a Calendar database created using SQLite for a year. We use this database to retrieve the work status ("HOLIDAY"or"WORKING").

* Why do we have such a database ? Why we need to know if the day is "WORKING" or "HOLIDAY" ?

          * To avoid showing the user's status if he works on holidays
          * During Holidays, the status of all users will be "OUT".      

**DATABASE INFORMATION**

* Has a single table with 3 columns - DATES, DAY, STATUS
* The DATES are all dates of the year, DAY represents Monday, Tuesday, . . and STATUS is Holiday or Working.
* We have assumed all Saturday and Sunday are holidays.
* Some National Holidays such as New year, Christmas, May day are also considered as holiday.
* Other days are all working days.


*  Then, We check if the current time is within the user specified office timings.
* Why do we do this ?
        * Same as for Checking the status of current day.

* Lastly, We check the Meeting calendar (ICS file) to know if the user presently has meeting. If he has meeting, we send "BUSY" to the Display, till the specified end time of the meeting.

**THE FLOW**

![](https://github.com/cscw-ws-14/group2/blob/master/UPDATED_FLOWS/Pre-Sensor.png)

* Check the status of the day from the main calendar using **CHECK MAIN CALENDAR* component and send result to the DECIDER.
* The **DECIDER** decides the flow based on the result.
* If, day status is WORKING, the DECIDER sends a signal (boolean) to **CHECK OFFICE TIMINGS** component.
* If, day status is HOLIDAY, the **DECIDER** sends "OUT" to the DISPLAY.
* The CHECK OFFICE TIMINGS component checks the current time and based on the user's office timings, sends the signal to DECIDER.
* If, time status is InTime, the DECIDER sends a signal (boolean) to **CHECK MEETING CALENDAR** component.
* If, time status is OutTime, the DECIDER sends "OUT" to the Display.
* The CHECK MEETING CALENDAR component checks if the user has meting or not and sends to DECIDER.
* if, meeting status is HasMeeting,the DECIDER sends "BUSY" to the Display.
* If, meeting status is NoMeeting, the Decider sends a signal(boolean) to BROADCAST component.

[BACK](https://github.com/cscw-ws-14/group2/wiki/Updated-FBP-Flow)            

[NEXT](https://github.com/cscw-ws-14/group2/wiki/In-Out-Part)
<h1>JAVA FBP</h1>
<h2>Components</h2>
* **USER (Compound)**
* **OUTPUT**
* **CHECK MEETING SCHEDULE**
* **CHECK IN/OUT STATUS (Compound)**
* **CHECK BUSY STATUS (Compound)**
* **READ INPUT**
* **FUSE INPUT**
* **IN/OUT CHECK**
* **BUSY CHECK**

<h3>Flow :</h3>

    Checks the Meeting Calendar Database if the user has Meeting/not. <br>

* **IN PORT**  : MEETING CALENDAR DATABASE<br>
* **OUT PORT** : MEETING YES/NO<br><br>
![](https://github.com/cscw-ws-14/group2/blob/master/INITIAL%20FLOW/Main_.png)

If user has Meeting , <br>
* **IN PORT**  : CHECK MEETING SCHEDULE<br>
* **OUT PORT** : IN/OUT STATUS<br>

if user don't have Meeting ,<br>
* **IN PORT**  : CHECK MEETING SCHEDULE<br>
* **OUT PORT** : OUTPUT<br><br>
![](https://github.com/cscw-ws-14/group2/blob/master/INITIAL%20FLOW/User_.png) <br><br>

User does'nt have any meeting, Get Motion sensor and pressure sensor values and if IN/OUT<br>
if Check IN/OUT is IN,<br>
* **IN PORT**  : IN/OUT STATUS <br>
* **OUT PORT** : BUSY <br><br>

if Check IN/OUT is OUT,<br>
* **IN PORT**  : IN/OUT STATUS<br>
* **OUT PORT** : OUTPUT<br><br>
![](https://github.com/cscw-ws-14/group2/blob/master/INITIAL%20FLOW/IN-OUT_.png) <br><br>

If User is IN,if BUSY/NOT<br>
* **IN PORT**  : CHECK BUSY STATUS<br>
* **OUT PORT** : OUTPUT<br><br>
![](https://github.com/cscw-ws-14/group2/blob/master/INITIAL%20FLOW/BUSY_.png)



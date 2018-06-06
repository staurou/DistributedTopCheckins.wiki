# Κατανεμημένα Συστήματα 2016
2η Φάση εργασίας  

Ομάδα 35  
3120005 - Αλιπράντης Ευστάθιος   
3110089 - Κοτρώτσιου Σταυρούλα  
3120176 - Στεργίου Νικόλαος  

Project code is located at github.com/staurou/DistributedTopCheckins    

## Report

The system consists of the following programs:  
* mapper - Handles the map operation
* reducer - Handles the reduce operation
* master - Responsible for accepting client request, forwarding them to the mappers, receiving the response from the reducer and sending the response to the client
* Client Application - provides a UI for sending requests to the system and viewing the results on a map

### Constructing the Application
The Client Application is implemented using HTML, CSS and JS languages. It provides the UI functionalities, the communication with the Master and the appearance of the results on the map. The Client Application is ported for Android using the WebView technology.
    
### Running the Application
When the application is started, the map of New York (or user's current location, if GPS enabled) will appear on full mobile screen. The desired geographical limits are defined by the south-west latitude/longitude and the north-east latitude/longitude of the current mobile viewport. The user can define the limits of time and date with two drop down buttons on the top of the screen, named "To" and "From".  
Το get the checkin results, the user can simply push the button "Get Checkins".  
The results are displayed alphabetically by markers and sorted by checkin count. When the user touches a marker, a window appears with the name of location, the total number of checkins and a button to see the photos on the specific place.  
Additionally, when the GPS is enable the user can see the location of his current position, pointed by a marker. The user can also submit a new Checkin using the button "New Checkin" on the bottom of the mobile screen. When this happens the user can take a photo and upload it to the server. The user is asked to select a POI of the ones that are nearby.

*The user views existing checkins*  
<img src="http://178.62.211.235/13509614_248762885515855_1112820295_o.png" height="500">
<img src="http://178.62.211.235/13523804_248762768849200_1598534658_o.png" height="500">
<img src="http://178.62.211.235/13467355_248762922182518_1180789509_o.png" height="500">
<img src="https://scontent-cdg2-1.xx.fbcdn.net/v/t34.0-12/13492788_248822155509928_1326383644_n.png?oh=78819d7329753b89cbe3d90d913fea5e&oe=576DA19B" height="500">  

*The user submits a new checkin*  
<img src="https://scontent-cdg2-1.xx.fbcdn.net/v/t34.0-12/13487689_248804018845075_583581323_n.png?oh=8602a3dff2adc1c93ac3ad4cbe3e23c7&oe=576C8277" height="500">
<img src="http://178.62.211.235/annasnitkinacheckin.png" height="500">

<br><br>

### Communication between programs
The Master and the Client communicate using Http Exchange protocol on a configurable Http port. All other programms communicate using TCP/IP sockets at configurable ports.
The data exchange format is textual JSON.

### Error handling
The Master, for each mapper, notes a variable called failCounter. When a connection with a mapper fails or throws exception for some reason, mapper's failures are incremented by one. When the fails reach the DEFAULT_MAPPER_FAIL_THRESHOLD, the mapper is removed from the master and a request is send to the reducer to no longer consider the specific mapper host.  
The connection between a mapper and the Master can be restored by following procedure:  
1) From the dist directory start the mapper again.  
2) From the dist directory run the master using -addmapper argument. This command finds the Master that already runs and makes a request to the current master's control port to add the new mapper.

_Handling Expired Requests_  
In order to handle requests that have not been executed, the Master and the Reducer have a timer that runs every few seconds and removes requests that:  
1. are older than two minutes, sending timeout message to the client.  
2. are marked as failed. For example, when the Master, during a request, can not communicate with a mapper for some reason, the current request is marked as failed and removed from the list the next time the timer will run (approximately in 2 seconds).   

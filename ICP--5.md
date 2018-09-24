**IN CLASS PROGRAMMING-5**

**NAME: PRAVALHIKA KAMPALLY**

**CLASS ID: 22**

**TEAM NO: 2**

> ## `OBJECTIVE:`
***

### `To display user's current location with a marker on the map along with coordinate details which include latitude, longitude using LOCATION SERVICE and GEOCODER class.`

> ## `INPUT AND OUTPUT:`
***

### `Two buttons TAKE PHOTOS and DISPLAY LOCATION has been created. On clicking the button TAKE PHOTOS it directs to the button TAKE PHOTO. `
![](https://github.com/pravalhika13/ASE-Assignments/blob/master/ICP5/Documentation/mainpagewithtwobuttons.jpg?raw=true)

### `The below screenshot shows the TAKE PHOTO button which allows us to the camera. HOME button leads us back to the previous page.
![](https://github.com/pravalhika13/ASE-Assignments/blob/master/ICP5/Documentation/photobutton_resized%20(2).jpg?raw=true) 

### `It asks for the camera access to allow Camera Maps Application to access the device location. By allowing we can take the photo which can be seen in the below screenshot.`
![](https://github.com/pravalhika13/ASE-Assignments/blob/master/ICP5/Documentation/accessingcamerapermission_resized%20(2).jpg?raw=true)

### `Photo can be taken which can be seen in the below screenshot. Later, on clicking the HOME button it redirects to the main page where two buttons TAKE PHOTOS and DISPLAY LOCATION are viewed.`
![](https://github.com/pravalhika13/ASE-Assignments/blob/master/ICP5/Documentation/aftertaking%20a%20pic.jpg?raw=true)

### `For location , click on button CLICK LOCATION. It asks for permission to allow access to device location.`
![](https://github.com/pravalhika13/ASE-Assignments/blob/master/ICP5/Documentation/accessinglocationpermission.jpg?raw=true)

### `A pointer is created to display the location in Google maps. User's location which includes User's address along with the specified latitude and longitude can be displayed.`
![](https://github.com/pravalhika13/ASE-Assignments/blob/master/ICP5/Documentation/locationwithlatlong_resized%20(2).jpg?raw=true)
![](https://github.com/pravalhika13/ASE-Assignments/blob/master/ICP5/Documentation/location%20in%20googlemaps.jpg?raw=true)

> ## `CODE:`
***

### `MyMapsActivity is created which involves geocoder process that can use either a location name which includes location's latitude and longitude values to get details regarding the address.`


![](https://github.com/pravalhika13/ASE-Assignments/blob/master/ICP5/Documentation/geacoder.PNG?raw=true)

### `Location services are used for pointing the user's location. Permission to allow Camera Maps Application to access the device  location. After allowing to this permission request it can get access to device location. `

### `GPS provider is used  to get the last known location. A marker point is created using Markeroptions label which indicates user's position i.e., user's address , latitude and longitude.`

![](https://github.com/pravalhika13/ASE-Assignments/blob/master/ICP5/Documentation/locationlogic.PNG?raw=true)

### `Few permissions are given for internet, camera, storage access etc. Project named ICP 5 is created to generate the Google API key. Particular generated key is given under android: value="_ my generated API key_".`
![](https://github.com/pravalhika13/ASE-Assignments/blob/master/ICP5/Documentation/geo%20api.PNG)

![](https://github.com/pravalhika13/ASE-Assignments/blob/master/ICP5/Documentation/googlegeoapi.PNG?raw=true)

> ### `CONCLUSION:`

Using Location services and Geocoder classes(respective API key is generated using Google maps API for our project)   user's current location along with the marker is created. It includes user's address, latitude and longitude information. Few access permissions are asked to get allowance to access user's location.


















 




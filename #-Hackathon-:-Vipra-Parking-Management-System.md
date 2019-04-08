# Introduction: 
We developed a streaming application for managing permits, users and giving the active permit/unauthorized parking information by reading of license plates.

**Our application is divided into 2 parts**
### 1. Web based admin application that can be used for:
* Managing parking organizations
* Managing users for the organization
* Managing customers for an organization.
* Managing vehicles for customers
* Managing Parking lots owned/operated by parking organizations. This id done by marking on a Google Map and recording Lat, long.
* Managing Parking permits.
* Admin dashboard which shows snapshot of parking lot utilization during the past week, month, year

### 2. A cross platform mobile app for:
The cross platform mobile app will be used by parking enforcement patrol. The app will use the phone camera as a license plate scanner. It identifies license plate Number with the GPS location of the camera and will provide visual feedback to the user if the vehicle has an active permit to park in the location. It will also record the scan details into the database along with the image for violations.

# Prerequisites/Technologies used to build our project:
* **Any IDE:** We are using WebStorm which assists us to use most popular frameworks.
* **Node.js:** Included into development environment. Required versions: 8x or 10x.
* **Expressjs :** helped us to rapid development of node based web and mobile applications.
* **npm:** It’s a registry used to manage dependencies for node.js.
* **Angular:** Installed Angular CLI globally using npm commands. 
* **Mongo DB:** a NoSQL database system
* **Mobile Vision Api:** The recognizer present in this api will determines the actual text in each block and segments it into lines and words in real-time, on device.
* **Google Map Api:** Google Map API is used to add new owned parking lots by drawing rectangle on google map and adding in system. Also, it is used to manage the lots by marking on Map.
* **Android SDK:** It is an open source and Linux-based operating system for android mobile applications.
* **Deployment:** We have deployed Node api at AWS and the end points are

"http://ec2-18-223-112-95.us-east-2.compute.amazonaws.com:3000/addLocation/getall"

"http://ec2-18-223-112-95.us-east-2.compute.amazonaws.com:3000/user/getallAccounts"

"http://ec2-18-223-112-95.us-east-2.compute.amazonaws.com:3000/user/getallPatrolUsers"

"http://ec2-18-223-112-95.us-east-2.compute.amazonaws.com:3000/permit"

# Application Screenshots

### Login as a Application Owner or Parking Organization

![](https://github.com/pavankotas/Hackathon/blob/master/Screenshots/Login.png)

### Add Parking locations

![](https://github.com/pavankotas/Hackathon/blob/master/Screenshots/new_location.png)

![](https://github.com/pavankotas/Hackathon/blob/master/Screenshots/list_location.png)

### Add and View Patrol Users

![](https://github.com/pavankotas/Hackathon/blob/master/Screenshots/add_patrol_user.png)

### Add and View Permits

![](https://github.com/pavankotas/Hackathon/blob/master/Screenshots/create_customer.png)

### LIP Scanning with Mobile

![](https://github.com/pavankotas/Hackathon/blob/master/Screenshots/Invalid.jpeg)

### Permit Validation
 
![](https://github.com/pavankotas/Hackathon/blob/master/Screenshots/valid%20user.png)
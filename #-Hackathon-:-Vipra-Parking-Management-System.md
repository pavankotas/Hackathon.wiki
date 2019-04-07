We developed a streaming application for managing permits, users and giving the active permit/unauthorized parking information by reading of license plates.

**Our application is divided into 2 parts**
1. ### Web based admin application that can be used for:
* Managing parking organizations
* Managing users for the organization
* Managing customers for an organization.
* Managing vehicles for customers
* Managing Parking lots owned/operated by parking organizations. (This can be done by marking on a Google Map and recording Lat, long)
* Managing Parking permits. (Permits can be issued for anywhere from 30-minute parking permit to monthly and annual permits)
* Permits will be issued to the customer and not to the vehicle. (However, only one permit can be used for one vehicle at a time)
* Organizations should have the ability to see real time information on their parking lots through the admin dashboard
* The admin dashboard should provide snapshot of parking lot utilization during the past week, month, year.

2. ### A cross platform mobile app for:
The cross platform mobile app will be used by parking enforcement patrol. The app will use the phone camera as a license plate scanner. It identifies license plate Number and the Issuing State and merges the information it gets from the LPR with the GPS location of the camera and will provide visual feedback to the user if the vehicle has an active permit to park in the location. It will also record the scan details into the database along with the image for violations.

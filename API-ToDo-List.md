## user.js
1. revoke token
- login
	- (re-)generate token
- logout
	- remove token
- sign-up
	- need access token
- change info
- add role
- change role permission
- change user's role
- block device (MAC address)
- remove a MAC blockage
- forget password

## patient.js
1. get the list of triage patients (searching)
	- will also be used for patients statistics
- get the list of consultation patients
- get the list of pharmacy patients
- get the list of patients based on searching terms
- add a visit record for a patient
	- front end will handle if it is a new visit or not
- add a triage record for a visit
- add a consultation record for a visit
- add a pharmacy record for a visit

## inventory.js
1. add a new item into inventory
- update inventory quantity
- update inventory item info
- get list of inventory (searching)
	- will also be used for inventory reports
- get list of expired inventory

## static.js
1. check for static data update
	- also a great way to check if the server is up
- update static data
- upload image and get the image id
- get image by image id
- find closest slum
- get apk

## auth.js
1. Check if (basic auth) username and password is correct
- Check if token exists
- Check if a user(token) have a specific permission

## other.js
1. Calculate distance between 2 coordinates

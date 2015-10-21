## user.js
- revoke token
- login
	- (re-)generate token
- logout
	- remove token
- sign-up
	- need access token
- change info
- change user permission
- block device

## patient.js
- get the list of triage patients
- get the list of consultation patients
- get the list of pharmacy patients
- get the list of patients based on searching terms
- add a visit record for a patient
	- front end will handle if it is a new visit or not
- add a triage record for a visit
- add a consultation record for a visit
- add a pharmacy record for a visit

## static.js
- check for static data update
	- also a great way to check if the server is up
- update static data
- upload image and get the image id
- get image by image id
- find closest slum

## inventory.js
- add a new item into inventory
- update inventory quantity
- update inventory item info
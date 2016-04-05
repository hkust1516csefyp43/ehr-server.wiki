###`attachments.js`
```json
{
    "attachment_id": "random_string", 
    "cloudinary_url": "http://sthsthsth.com", 
    "create_timestamp": "2016-03-19T10:36:34.525Z", 
    "file_name": "testing.jpg", 
    "user_id": "acwaeoiwlin"
}
```
- [DONE] `GET /attachments/`
- [DONE] `GET /attachments/:id`
- [DONE] `POST /attachments/`
- [DONE] `PUT /attachments/:id`
- [DONE] `DELETE /attachments/:id`

###`blocked_devices`
```json
{
    "blocked_device_id": "random_string", 
    "create_timestamp": "2016-03-19T09:18:57.337Z", 
    "expiry_timestamp": "2016-03-19T09:18:57.524Z", 
    "remark": "description", 
    "reporter_id": "2", 
    "victim_id": "2"
}
```
- [DONE] `GET /blocked_devices/`
- [DONE] `GET /blocked_devices/:id`
- [DONE] `POST /blocked_devices/`
- [DONE] `PUT /blocked_devices/:id`
- [DONE] `DELETE /blocked_devices/:id`

###`blood_types.js`
```json
{
    "blood_type": "O+", 
    "blood_type_id": "random_string"
}
```
- [DONE] `GET /blood_types/`
    - Get list of blood types
- [DONE] `GET /blood_types/:id`
    - Get ablood type by id
- [DONE] `PUT /blood_types/:id`
    - Edit a blood type by id
- [DONE] `POST /blood_types/`
    - Add a blood type
- [DONE] `DELETE /blood_types/:id`
    - Delete a blood type by id

###`clinics.js`
```json
{
    "clinic_id": "random_string", 
    "country_id": "random_string", 
    "create_timestamp": "2016-03-07T14:59:07.513Z", 
    "english_name": "Cannal Side", 
    "is_active": true, 
    "is_global": false, 
    "latitude": null, 
    "longitude": null, 
    "native_name": null, 
    "remark": null, 
    "suitcase_id": "random_string"
}
```
- [DONE] `GET /clinics/`
    - [DONE] get list of clinics name and id
    - [DONE] get list of clinics
- [DONE] `GET /clinics/:id`
    - Get clinic according to id
- [DONE] `POST /clinics/`
    - Create new clinic
- [DONE] `PUT /clinics/:id`
    - edit clinic according to id
- [DONE] `DELETE /clinics/:id`
    - delete clinic according to id
    
### `comments.js`
```json
{
    "comment": "comment", 
    "comment_id": "random_string", 
    "create_timestamp": "2016-03-21T02:12:24.626Z", 
    "user_id": "random_string", 
    "visit_id": "random_string"
}
```
- No `GET /comments/` and `PUT /comments/:id`
- [DONE] `GET /comments/:vid`
    - not comment_id but visit_id
- [DONE] `POST /comments/:vid`
    - require visit id
    - will automatically get user_id from token
- [DONE] `DELETE /comments/:id`
    - Cannot delete comment that is not yours
    - will automatically get user_id from token
    
### `countries.js`
```json
{
    "country_id": "random_string", 
    "create_timestamp": "2016-03-07T14:58:41.447Z", 
    "emoji": "🇰🇭", 
    "english_name": "Cambodia", 
    "native_name": "កម្ពុជា", 
    "phone_country_code": 855, 
    "phone_number_syntax": "dddddddddd"
}
```
- [DONE] `GET /countries/`
- [DONE] `GET /countries/:id`
- [DONE] `POST /countries/`
- [DONE] `PUT /countries/:id`
- [DONE] `DELETE /countries/:id`
    
### `document_types.js`
```json
{
    "document_type_id": "random_string", 
    "type": "hpi"
}
```
- [DONE] `GET /document_types/`
- [DONE] `PUT /document_types/:id`
- [DONE] `POST /document_types/`
- [DONE] `DELETE /document_types/:id`

### `emergency_contacts.js`
```json
{
    "create_timestamp": "2016-03-21T02:59:46.302Z", 
    "email_1": null, 
    "email_2": null, 
    "email_3": null, 
    "emergency_contact_id": "random_string", 
    "name": "marshell", 
    "phone_number_1": null, 
    "phone_number_2": null, 
    "phone_number_3": null, 
    "relationship_description": null, 
    "remark": null, 
    "user_id": "acwaeoiwlin"
}
```
- [DONE] `GET /emergency_contacts/:uid`
- [DONE] `PUT /emergency_contacts/:id`
- [DONE] `POST /emergency_contacts/:uid`
- [DONE] `DELETE /emergency_contacts/:id`

###`genders.js`
```json
{
    "description": "Male", 
    "gender_id": "random_string"
}
```
- [DONE] `GET /genders/`
- [DONE] `PUT /genders/:id`
- [DONE] `POST /genders/`
- [DONE] `DELETE /genders/:id`

### `keywords.js`
```json
{
    "advice": true, 
    "allergen": false, 
    "chief_complain": false, 
    "diagnosis": false, 
    "education": true, 
    "follow_up": false, 
    "general": false, 
    "investigation": false, 
    "keyword": "drink more water", 
    "keyword_id": "random_string", 
    "medication_form": false, 
    "medication_frequency": false, 
    "medication_route": false, 
    "relationship_type": false, 
    "screening": false, 
    "unit": false
}
```
- [DONE] `GET /keywords/`
- [DONE] `GET /keywords/:id`
- [DONE] `PUT /keywords/:id`
- [DONE] `POST /keywords/`
- [DONE] `DELETE /keywords/:id`

### `medication_variants.js`
```json
{
    "form": "tablet", 
    "medication_id": "random_string", 
    "medication_variant_id": "random_string", 
    "name": "idk", 
    "remark": null, 
    "stock": 0, 
    "strength": "40000", 
    "suitcase_id": "random_string", 
    "user_id": "random_string"
}
```
- [DONE] `GET /medication_variants/`
- [DONE] `GET /medication_variants/:id`
- [DONE] `PUT /medication_variants/:id`
- [DONE] `POST /medication_variants/`
- [DONE] `DELETE /medication_variants/:id`

### `medications.js`
```json
{
    "create_timestamp": "2016-03-20T02:45:33.535Z", 
    "medication": "a name", 
    "medication_id": "random_string", 
    "user_id": "random_string"
}
```
- [DONE] `GET /medications/`
- [DONE] `GET /medications/:id`
- [DONE] `POST /medications/`
- [DONE] `PUT /medications/:id`
- [DONE] `DELETE /medications/:id`

###`notifications.js`
```json
{
    "message": "sth sth sth", 
    "notification_id": "random_string", 
    "read": false, 
    "remind_date": "2016-03-18T00:00:00.000Z", 
    "user_id": "random_string"
}
```
- [DONE] `GET /notifications/`
- [DONE] `POST /notifications/`
- [DONE] `PUT /notifications/:id`
- [DONE] `DELETE /notifications/:id`

### `pharmacies.js`
```json
 {
    "pharmacy_id": "random_string", 
    "user_id": "random_string", 
    "visit_id": "random_string"
}
```
- [DONE] `GET /pharmacies/`
- [DONE] `GET /pharmacies/:id`
- [DONE] `PUT /pharmacies/:id`
- [DONE] `POST /pharmacies/`
- [DONE] `DELETE /pharmacies/:id`

### `prescriptions.js`
```json
{
    "consultation_id": "random_string", 
    "medication_id": "random_string", 
    "prescription_detail": "125 tid 10/7", 
    "prescription_id": "random_string"
}
```
- [DONE] `GET /prescriptions/`
- [DONE] `GET /prescriptions/:id`
- [DONE] `POST /prescriptions/`
- [DONE] `PUT /prescriptions/:id`
- [DONE] `DELETE /prescriptions/:id`

### `related_data.js`
```json
{
    "category": 3, 
    "consultation_id": "random_string", 
    "data": "Data 4", 
    "rd_id": "random_string", 
    "remark": "remark 4"
}
```
- [DONE] `GET /related_data/`
- [DONE] `GET /related_data/:id`
- [DONE] `PUT /related_data/:id`
- [DONE] `POST /related_data/`
- [DONE] `DELETE /related_data/:id`

### `relationships.js`
```json
{
    "patient_id_1": "random_string", 
    "patient_id_2": "random_string", 
    "relationship_id": "random_string", 
    "remark": "batman v superman"
}
```
- [DONE] `GET /relationships/`
- [DONE] `PUT /relationships/:id`
- [DONE] `POST /relationships/`
- [DONE] `DELETE /relationships/:id`

###`suitcases.js`
```json
{
    "suitcase_id": "random_string", 
    "suitcase_name": "Cannal Side"
}
```
- [DONE] `GET /suitcases/`
    - Get list of suitcases
- [DONE] `GET /suitcases/:id`
    - Get a suitcase according to id
- [DONE] `PUT /suitcases/:id`
    - Edit a suitcase item according to id    
- [DONE] `POST /suitcases/:id`
    - Add a suitcase item
- [DONE] `DELETE /suitcases/:id`
    - Delete a suitcase according to id

Need checking
====================
### `consultations.js`
### `consultaion_attachments.js`
### `documents.js`
### `investigations.js`
### `patients.js`
### `triages.js`
```json
{
    "chief_complains": "headache, flu, skin turns red around nose", 
    "diastolic": 80, 
    "edited_in_consultation": false, 
    "end_timestamp": "2016-03-11T03:29:42.715Z", 
    "head_circumference": null, 
    "heart_rate": 70, 
    "height": null, 
    "last_deworming_tablet": null, 
    "remark": "just move to this slum", 
    "respiratory_rate": null, 
    "spo2": 97, 
    "start_timestamp": "2016-03-11T03:29:42.715Z", 
    "systolic": 100, 
    "temperature": 36.7, 
    "triage_id": "random_string", 
    "user_id": "random_string", 
    "visit_id": "random_string", 
    "weight": 60.4
}
```
### `visits.js`
```json
{
    "create_timestamp": "2016-04-04T15:00:20.505Z", 
    "next_station": 1, 
    "patient_id": "random_string", 
    "tag": 1, 
    "visit_id": "random_string"
}
```

In Progress
====================
Ask Ricky?
    
`TODO`
====================
### `roles.js`
- Only admin can edit permissions
### `users.js`
- PUT
    - only admin can PUT users.role

Old stuff (i.e. just for reference)
====================
            
#`users.js` or sth else
- `GET /users/`
    - Login
        - params/headers
            - username
            - password
            - clinic_id
            - device_id
        - response
            - the whole user row - salt - processed_password + list of permissions + list of device_id of myself (same user_id)
    - Get user info (e.g. profile page in the app)
        - params/headers
            - access token
        - response
            - the whole user row - salt - processed_password + list of permissions + list of device_id of myself (same user_id)
    - Refresh access token
        - params/headers
            - refresh token
            - (now expired) access token
            - device_id
        - response
            - (new) access token
- `POST /users/`
    - create new user
- `PUT /users/:id`
    - update user
- `GET /users/notifications/:id`
    - Get list of notifications of myself
    - Get list of notifications of someone else
        - params
            - access token with permission `access_any_notification`
- `PUT /users/notifications/:id`
    - edit notification (incl. mark as read)
- `POST /users/notifications/`            
    - add notification (global)
    - add notification (multiple users)
    - add notification (1 user)
- `DELETE /users/notifications/:id`
    - delete notification
- `DELETE /users/token/:id`
    - revoke one of my token (same user_id)
        - params
            - username
            - password
- `POST ?`
    - add a device_id to blocked list
- `DELETE ?`
    - revoke device_id from blocked list
- `?`
    - Logout (i.e. remove access & refresh tokens)
- `POST ?`
    - Add emergency contact
- `GET /users/roles/`
- `PUT /users/roles/:id`
- `POST /users/roles/`
- `DELETE /users/roles/:id` 

#`patients.js` or sth else
- `GET /patients/`
    - Get list of patients
- `GET /patients/:id`
    - Get all info of a patient
- `POST /patients/`
    - add new patient
- `PUT /patients/:id`
    - update patient's static info
- [not sure] `DELETE /patients/:id`
    - declare patient is dead
- `POST /documents/:id`
    - add new document and attach to a patient (:id)
- `GET /documents/:id`
    - get a document by document_id
- `PUT /documents/:id`
    - edit a document by document_id
    
#`visits.js` or sth else
- `GET /visits/:id`
    - get list of visits for a patient
- `GET /visits/:uid/:vid`
    - get all info of a visit
- `POST /visits/triages/:id`
    - Existing patient & new visit & new triage
- `POST /visits/consultations/`
    - New consultation
        - should I just pass the whole prescriptions and other stuff
- `POST /visits/pharmacies/` 
    - New pharmacy
- `PUT /visits/triages/`
- `PUT /visits/consultations/`
- `PUT /visits/pharmacies/`
- `DELETE /visits/triages/`
- `DELETE /visits/consultations/`
- `DELETE /visits/pharmacies/
- `GET ?`
    - get pdf/doc of a visit
        - not sure what needs to be include but they want it anyway -_-
            - libraries that might be useful
                - https://github.com/open-xml-templating/docxtemplater
                - https://github.com/Ziv-Barber/officegen
                - https://github.com/vtloc/officegen
                - https://github.com/MrRio/jsPDF
                - https://github.com/kingsquare/node-livedocx
    
#`medications.js` or sth else
- `GET /medications/`
    - Get list of medications
- `GET /medications/:id`
    - Get a medication and its variants
- `GET /medications/variants/`
    - Get list of medicaiton variants of all medications
- `PUT /medications/variants/:id`
    - edit medication variant (or whatever)
    - flag a medication variant (or whatever) as not available/insufficient/available
- `PUT /medications/:id`
    - edit a medication
- `POST /medications/`
    - new medication
- `POST /medications/:id`
    - new medication variant (or whatever)
- `DELETE /medications/:id`
    - delete medication
        - need to check if there is any medication variants left
- `DELETE /medications/variants/:id`
    - delete medication variant
    


#`TBC` 
- `POST ?`
    - upload file
- `GET ?`
    - download file
- `GET ?`
    - get system status
        - response
            - server app version
            - node.js version
            - system time
            - how long has the system been running
            - etc
- `POST ?`
    - add prescription
- `GET ?`
    - daily report
        - e.g. how many patients for a day, what kind of diseases they have, etc
        - will provide excel template asap
- `GET ?`
    - monthly report
- `?`
    - Sync with cloud
- `?`
    - Get from cloud
- `GET ?/ehr.apk/`
    - Get ehr.apk (the latest version)
    
# `login.js`?
``` 
if (access token exist in header) {
	//get user logic
    check permission >> callback
	    "select user.*, role.*, token.* where user_id=the user id in token" >> callback{
        	return result	
        }
} else if (refresh token & device_id exist in header) {
	//give new access token
    UPDATE access token where device_id = sth1 & refresh_token = sth2
} else if (username & pw & device_id are all NOT null) {
	//login logic
    select salt, pp from user where username = username >> callback {
      calculate pp and compare
      if (correct) {
          access token = random string
          refresh token = random string
          UPDATE access token & refresh_token where device_id=sth >> callback {
          	if (empty) {	//update failure
            	INSERT access token & refresh_token where device_id=sth >> callback {
                	if (!empty) {		//insert successful
                    	"select user.*, role.*, token.* where user_id=the user id in token" >> callback {
		                	return result	
        		        }
                    } else {			//insert failure
                    	5XX
                    }
                }
            } else {		//update successful
            	"select user.*, role.*, token.* where user_id=the user id in token" >> callback {
                	return result	
                }
            }
          }
      } else {
          4XX
      }
    }
} else {
	4XX
}
```
# List of APIs needed

To ricky: you can reorganize/rename/etc them if necessary.   
And can you organize them for me? thanks

#`locations.js` or sth else
- `GET /locations/clinics/`  
    - Get list of clinics name & id
        - no params
    - Get list of clinics
        - params/headers
            - access token
- `GET /locations/clinics/:id`
    - Get a clinic object
        - params/headers
            - access token
            - clinic id
- `POST /locations/clinics/`
    - add clinics
- `POST /locations/countries/`
    - add country
- `GET /locations/countries/`
    - get list of countries
- `GET /locations/countries/:id`
    - get info of a country
            
#`users.js` or sth else
- `GET /users/`
    - Login
        - params/headers
            - username
            - password
            - clinic_id
            - device_id
        - response
            - the whole user row - salt - processed_password + list of permissions
    - Get user info (e.g. profile page in the app)
        - params/headers
            - access token
        - response
            - the whole user row - salt - processed_password + list of permissions
    - Refresh access token
        - params/headers
            - refresh token
            - (now expired) access token
            - device_id
        - response
            - (new) access token
- `POST /users/`
    - create new user
- `PUT /users/`
    - update user
- `GET /users/notifications/:id`
    - Get list of notifications of myself
    - Get list of notifications of someone else
        - params
            - access token with permission `access_any_notification`

#`patients.js` or sth else
- `GET /patients/`
    - Get list of patients
- `GET /patients/:id`
    - Get all info of a patient
    
#`visits.js` or sth else
- `POST /visit/triage/`
    - New patient & new visit & new triage
- `POST /visit/triage/:id`
    - Existing patient & new visit & new triage
- `POST ?`
    - New consultation
        - should I just pass the whole prescriptions and other stuff
    
#`medications.js` or sth else
- `GET ?`
    - Get list of medications
- `PUT ?`
    - flag a medication variant (or whatever) as not available/insufficient/available
- `POST ?`
    - new medication
- `POST ?`    
    - new medication variant (or whatever)

#`TBC`
- `PUT ?` 
    - Set API end points (edit `configs.json`)
- `GET ?`
    - Get list of keywords
        -params
            - access token
            - category (optional)
- `GET ?`
    - Get list of blood types
- `GET ?`
    - Get list of genders
- `POST ?`
    - upload file
- `GET ?`
    - download file
- `GET ?`
    - system status
- `POST ?`
    - add prescription


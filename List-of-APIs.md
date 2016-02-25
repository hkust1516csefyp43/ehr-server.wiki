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
- `PUT /users/`
    - update user
- `GET /users/notifications/:id`
    - Get list of notifications of myself
    - Get list of notifications of someone else
        - params
            - access token with permission `access_any_notification`
- `DELETE ?`
    - revoke one of my token (same user_id)
        - params
            - username
            - password
- `?`
    - add a device_id to blocked list
- `?`
    - revoke device_id from blocked list

#`patients.js` or sth else
- `GET /patients/`
    - Get list of patients
- `GET /patients/:id`
    - Get all info of a patient
    
#`visits.js` or sth else
- `GET /visit/:id`
    - get all info related to a visit (incl. all 3 stations if available)
- `POST /visit/triage/`
    - New patient & new visit & new triage
- `POST /visit/triage/:id`
    - Existing patient & new visit & new triage
- `POST ?`
    - New consultation
        - should I just pass the whole prescriptions and other stuff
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
- `GET ?`
    - Get list of medications
- `PUT ?`
    - edit medication variant (or whatever)
    - flag a medication variant (or whatever) as not available/insufficient/available
- `PUT ?`
    - edit a medication
- `POST ?`
    - new medication
- `POST ?`    
    - new medication variant (or whatever)

#`TBC`
- `PUT ?`
    - Set API end points (edit `config.json`)
        - Not sure if only 1 API for the whole `config.json` or 1 for each item 
- `GET ?`
    - Get list of keywords
        - params
            - access token
            - category (optional)
- `POST ?`
    - Add new keyword
- `PUT ?:id`
    - edit a keyword
- `DELETE ?:id`
    - Delete keyword
- `GET ?`
    - Get list of blood types
- `GET ?`
    - Get list of genders
- `POST ?`
    - add new gender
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
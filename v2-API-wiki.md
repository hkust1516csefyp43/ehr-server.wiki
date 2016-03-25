How to access it
=========================

| Environment                                              | HTTP  | Host                  | Port | Remark         |
|----------------------------------------------------------|-------|-----------------------|------|----------------|
| [Production@Heroku]()                                    | https | one2one.herokuapp.com | N/A  | Not yet deploy |
| [Demo/Development@Heroku](https://ehr-api.herokuapp.com) | https | ehr-api.herokuapp.com | N/A  |                |
| [Local@WebStorm](http://localhost:3000)                  | http  | localhost             | 3000 |                |
| Raspberry Pi                                             | http  | 192.168.0.123         | 3000 |                |

# Useful tools

## Testing

### Postman
This Chrome app allows us to easily make complicated API calls without the need to remember to all parameter, headers, etc. Go to Chrome Web Store and download it, login to our account and enjoy.

### JMeter
This is basically a super charged version of Postman. Not only does it allows making API calls with multiple threads and in loop, you can also write codes to make do further checking (i.e. Assertion). You can write your own codes to check if the response is not only available but also valid. It is already available in our Google drive folder. 

## Coding

### JSHint

[GitHub Page](https://github.com/jshint/jshint)

Usage: Find errors in JavaScript codes

Installation: 
```
sudo npm install -g ???
```

Sample:

```bash
jshint v1/		//check every *.js file in folder "v1"
jshint database.js //just check that file
```

#### PgSanity

[GitHub Page](https://github.com/markdrago/pgsanity)

Usage: Find errors in PostgreSQL *.sql file

Installation: [Link to installation guide]()

## Random tips

- NEVER use `sudo npm install -save XXX`. It alters the permission of package.json and mess everything up

## Data format

### password
- Minimal length is 8 character
- Must contain at least 1 arabic number (0-9)
- Must contain at least 1 english character (a-z, A-Z)
- - Must only consists of these characters
	- a-z
	- A-Z
	- 0-9
	<!-- - !#$%&'*+-/=?^_`{|}~
- Sample:
	- !#$%&'*+7OPLKJHGFDSAZjhgfdsazxcvbnm -->

### email (text)
- Minimal length is 3
- Must contain "@" not as the first nor last character
- "." Must not be the first nor last character
- Must only consists of these characters
	- a-z
	- A-Z
	- 0-9
	<!-- - !#$%&'*+-/=?^_`{|}~ -->

### address (text)

### phone (text)
- No standard format

### text

### access_token (text)
- Random string with length of 255
- [Implementation] (https://scotch.io/tutorials/authenticate-a-node-js-api-with-json-web-tokens)

### refresh_token (text)
- Random string with length of 255

### station_integer (smallint)
| station     |id |
|-------------|---|
| Triage      |`1`|
| Consultation|`2`|
| Pharmacy    |`3`|

## Status code
|Status code|Meaning                                                  |
|-----------|---------------------------------------------------------|
|`200`      |Successful                                               |
|`201`      |Something create (account, visit, patient, etc)          |
|`400`      |Somthing's wrong (Usually bugs)                          |
|`403`      |You have no permission (permission = false in role table)|
|`409`      |Some kind of conflict                                    |
|`497`      |Token does not exist                                     |
|`498`      |Token expired                                            |
|`499`      |You have not provide token to me                         |

## Permissions
### Rules on creating new permission
- nouns should be singular
- If the action are listed in the following table, it must start with their corresponding prefix

| Action               | Prefix | Example       |
|----------------------|--------|---------------|


### List of permissions

Detail
==================

## By files

### `clinics.js`
####`GET /clinics/` (A)
##### Sample output
```
[
    {
        "clinic_id": "2", 
        "english_name": "House Above Water"
    },
    {
        "clinic_id": "5", 
        "english_name": "Banteay Slaek"
    }, 
    {
        "clinic_id": "cewc3wef", 
        "english_name": "Cannal Side"
    }
]
```
####`GET /clinics/` (B)

####`GET /blood_types/`

```

[
    {
        "blood_type": "A", 
        "blood_type_id": "1"
    }, 
    {
        "blood_type": "B", 
        "blood_type_id": "2"
    }, 
    {
        "blood_type": "AB", 
        "blood_type_id": "3"
    }, 
    {
        "blood_type": "O2", 
        "blood_type_id": "4"
    }
]
```

## By tasks

| Task                                                             | [HTTPie](https://github.com/jkbrzt/httpie)                              | URL                                                                              | Remark                                 |
|------------------------------------------------------------------|-------------------------------------------------------------------------|----------------------------------------------------------------------------------|----------------------------------------|
| Login                                                            |                                                                         |                                                                                  |                                        |
| Get the list of post-triage station patients from a clinic       | `http localhost:3000/v2/patient/ token==1 next_station==1 clinic_id==2` | https://ehr-testing.herokuapp.com/v2/patient/?token=1&next_station=1&clinic_id=2 | The header will be moved to the header |
| Get the list of pre-consultation station patients from a clinic  | ditto                                                                   | ditto                                                                            | ditto                                  |
| Get the list of all patients from a clinic                       | `http localhost:3000/v2/patient/ token==1 clinic_id==2`                 | https://ehr-testing.herokuapp.com/v2/patient/?token=1&clinic_id=2                | The header will be moved to the header |
| Get the list of post-consultation station patients from a clinic | `http localhost:3000/v2/patient/ token==1 next_station==2 clinic_id==2` | https://ehr-testing.herokuapp.com/v2/patient/?token=1&next_station=2&clinic_id=2 | The header will be moved to the header |
| Get the list of pre-pharmacy patients from a clinic              | ditto                                                                   | ditto                                                                            | ditto                                  |
| Get the list of all of today's patients from a clinic            |                                                                         |                                                                                  |                                        |
| Get the list of blood types                                      | `http localhost:3000/v2/blood_types/ token:1`                           | https://ehr-testing.herokuapp.com/v2/blood_types/                                | See the `token:1`? It's in the header  |
| Get a blood type by id                                           | `http localhost:3000/v2/blood_types/1 token:1`                          | https://ehr-testing.herokuapp.com/v2/blood_types/                                | See the `token:1`? It's in the header  |
| Edit a bloog type by id                                          | `http PUT localhost:3000/v2/blood_types/1 token:1 blood_type=O2`        | https://ehr-testing.herokuapp.com/v2/blood_types/                                | See the `token:1`? It's in the header  |
| Add a new blood type                                             | `http POST localhost:3000/v2/blood_types/ token:1 blood_type=Z`         | https://ehr-testing.herokuapp.com/v2/blood_types/                                | See the `token:1`? It's in the header  |
| Delete a blood type by id                                        | TBC                                                                     |                                                                                  |                                        |
| Get the list of visits                                           | TBC                                                                     |                                                                                  |                                        |
| Add a new visits                                                 | TBC                                                                     |                                                                                  |                                        |


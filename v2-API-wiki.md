How to access it
=========================

| Environment                                              | HTTP  | Host                      | Port | Remark         |
|----------------------------------------------------------|-------|---------------------------|------|----------------|
| [Production@Heroku]()                                    | https | one2one.herokuapp.com     | N/A  | Not yet deploy |
| [Demo/Development@Heroku](https://ehr-api.herokuapp.com) | https | ehr-api.herokuapp.com     | N/A  |                |
| [Testing@Heroku](https://ehr-testing.herokuapp.com)      | https | ehr-testing.herokuapp.com | N/A  |                |
| [Local@WebStorm](http://localhost:3000)                  | http  | localhost                 | 3000 |                |
| Raspberry Pi                                             | http  | 192.168.0.194             | 3000 |                |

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
```bash
sudo npm install -g jshint
```

Sample:

```bash
jshint v1/            //check every *.js file in folder "v1"
jshint database.js    //just check that file
```

#### PgSanity

[GitHub Page](https://github.com/markdrago/pgsanity)

Usage: Find errors in PostgreSQL *.sql file

Installation: [Link to installation guide]()

## Random tips

- NEVER use `sudo npm install -save XXX`. It alters the permission of package.json and mess everything up

## Data format

### text
- See the document from [PostgreSQL](http://www.postgresql.org/docs/current/static/datatype-character.html)

### password
- `text` in PostgreSQL
- Minimal length is 4 characters

### email (text)
- Minimal length is 3 characters
- Must contain "@" not as the first nor last character
- "." Must not be the first nor last character
- Must only consists of these characters
	- a-z
	- A-Z
	- 0-9

### address
- `text` in PostgreSQL
- Minimal length is 3 characters

### phone
- `text` in PostgreSQL
- No standard format, check according to it's phone syntax

### random string
- `text` in PostgreSQL
- Combination of a-z, A-Z and 0-9 (base-62)

### token
- sub-class of [random string](#random string)
- Random string of length 16

### station_integer
It is just `smallint` in PostgreSQL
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

## List of permissions

TODO

Detail
==================

## By files

### `attachments.js`
#### `GET /attachments/`
##### Input parameters
| Param            | Where  | Optional | Type                          | Sample | Remark                            |
|------------------|--------|----------|-------------------------------|--------|-----------------------------------|
| token            | header | no       | [access token](#token)        |        | Permission:`attachments_read`     |
| cloudinary_url   | query  | yes      | text                          |        |                                   |
| file_name        | query  | yes      | text                          |        |                                   |
| user_id          | query  | yes      | text                          |        |                                   |
| offset           | query  | yes      | integer                       |        |                                   |
| sort_by          | query  | yes      | integer                       |        |                                   |
| limit            | query  | yes      | integer                       |        |                                   |

##### Sample output
```json
[
    {
        "attachment_id": "wee2X3Ys", 
        "cloudinary_url": "http://sthsthsth.com", 
        "create_timestamp": "2016-03-19T10:36:34.525Z", 
        "file_name": "2ECmGPxP.jpg", 
        "user_id": "QedFScb2"
    },
    {
        "attachment_id": "WjGFs13K", 
        "cloudinary_url": "http://sthsthsth.com", 
        "create_timestamp": "2016-03-19T10:36:34.525Z", 
        "file_name": "2ECmGPxP.jpg", 
        "user_id": "QedFScb2"
    }   
]
```

#### `GET /attachments/:id`
##### Input parameters
| Param            | Where  | Optional | Type                          | Sample | Remark                            |
|------------------|--------|----------|-------------------------------|--------|-----------------------------------|
| token            | header | no       | [access token](#token)        |        | Permission:`attachments_read`     |
| id               | params | no       | text                          |        |                                   |
##### Sample output
```json
{
    "attachment_id": "wee2X3Ys", 
    "cloudinary_url": "http://sthsthsth.com", 
    "create_timestamp": "2016-03-19T10:36:34.525Z", 
    "file_name": "2ECmGPxP.jpg", 
    "user_id": "QedFScb2"
}
```

#### `POST /attachments/`
##### Input parameters
| Param            | Where  | Optional | Type                          | Sample | Remark                            |
|------------------|--------|----------|-------------------------------|--------|-----------------------------------|
| token            | header | no       | [access token](#token)        |        | Permission:`attachments_write`    |
| cloudinary_url   | body   | yes      | text                          |        |                                   |
| file_name        | body   | yes      | text                          |        |                                   |
##### Sample output
```json
{
    "attachment_id": "wee2X3Ys", 
    "cloudinary_url": "http://sthsthsth.com", 
    "create_timestamp": "2016-03-19T10:36:34.525Z", 
    "file_name": "2ECmGPxP.jpg", 
    "user_id": "QedFScb2"
}
```

#### `PUT /attachments/:id`
##### Input parameters
| Param            | Where  | Optional | Type                          | Sample | Remark                            |
|------------------|--------|----------|-------------------------------|--------|-----------------------------------|
| token            | header | no       | [access token](#token)        |        | Permission:`attachments_write`    |
| id               | params | no       | text                          |        |                                   |
| cloudinary_url   | body   | yes      | text                          |        |                                   |
| file_name        | body   | yes      | text                          |        |                                   |
| user_id          | body   | yes      | text                          |        |                                   |
##### Sample output
```json
{
    "attachment_id": "wee2X3Ys", 
    "cloudinary_url": "http://sthsthsth.com", 
    "create_timestamp": "2016-03-19T10:36:34.525Z", 
    "file_name": "2ECmGPxP.jpg", 
    "user_id": "QedFScb2"
}
```

#### `DELETE /attachments/:id`
##### Input parameters
| Param            | Where  | Optional | Type                          | Sample | Remark                            |
|------------------|--------|----------|-------------------------------|--------|-----------------------------------|
| token            | header | no       | [access token](#token)        |        | Permission:`attachments_write`    |
| id               | params | no       | text                          |        |                                   |
##### Sample output
```json
{
    "attachment_id": "wee2X3Ys", 
    "cloudinary_url": "http://sthsthsth.com", 
    "create_timestamp": "2016-03-19T10:36:34.525Z", 
    "file_name": "2ECmGPxP.jpg", 
    "user_id": "QedFScb2"
}
```

### `blocked_devices.js`
#### `GET /blocked_devices/`
##### Input parameters
| Param            | Where  | Optional | Type                          | Sample | Remark                            |
|------------------|--------|----------|-------------------------------|--------|-----------------------------------|
| token            | header | no       | [access token](#token)        |        | Permission:`blocked_devices_read` |
| expiry_timestamp | query  | yes      | timestamp                     |        |                                   |
| reporter_id      | query  | yes      | text                          |        |                                   |
| victim_id        | query  | yes      | text                          |        |                                   |
| remark           | query  | yes      | text                          |        | Don't have to be exact            |
| offset           | query  | yes      | integer                       |        |                                   |
| sort_by          | query  | yes      | integer                       |        |                                   |
| limit            | query  | yes      | integer                       |        |                                   |
##### Sample output
```json
[
    {
        "blocked_device_id": "NRudXXp2", 
        "create_timestamp": "2016-03-19T09:18:57.337Z", 
        "expiry_timestamp": "2016-03-19T09:18:57.524Z", 
        "remark": "description", 
        "reporter_id": "5hWrkaAx", 
        "victim_id": "sKxjet4G"
    },
    {
        "blocked_device_id": "zrP3DqaM", 
        "create_timestamp": "2016-03-19T09:18:57.337Z", 
        "expiry_timestamp": "2016-03-19T09:18:57.524Z", 
        "remark": "description", 
        "reporter_id": "N9KHd2pj", 
        "victim_id": "2YmrRHa6"
    }
]
```

#### `GET /blocked_devices/:id`
##### Input parameters
| Param            | Where  | Optional | Type                          | Sample | Remark                            |
|------------------|--------|----------|-------------------------------|--------|-----------------------------------|
| token            | header | no       | [access token](#token)        |        | Permission:`blocked_devices_read` |
| id               | params | no       | text                          |        |                                   |
##### Sample output
```json
{
    "blocked_device_id": "zrP3DqaM", 
    "create_timestamp": "2016-03-19T09:18:57.337Z", 
    "expiry_timestamp": "2016-03-19T09:18:57.524Z", 
    "remark": "description", 
    "reporter_id": "N9KHd2pj", 
    "victim_id": "2YmrRHa6"
}
```

#### `POST /blocked_devices/`
##### Input parameters
| Param            | Where  | Optional | Type                          | Sample | Remark                             |
|------------------|--------|----------|-------------------------------|--------|------------------------------------|
| token            | header | no       | [access token](#token)        |        | Permission:`blocked_devices_write` |
| expiry_timestamp | body   | yes      | timestamp                     |        |                                    |
| reporter_id      | body   | no       | text                          |        |                                    |
| victim_id        | body   | no       | text                          |        |                                    |
| remark           | body   | yes      | text                          |        |                                    |
##### Sample output
```json
{
    "blocked_device_id": "zrP3DqaM", 
    "create_timestamp": "2016-03-19T09:18:57.337Z", 
    "expiry_timestamp": "2016-03-19T09:18:57.524Z", 
    "remark": "description", 
    "reporter_id": "N9KHd2pj", 
    "victim_id": "2YmrRHa6"
}
```

#### `PUT /blocked_devices/:id`
##### Input parameters
| Param            | Where  | Optional | Type                          | Sample | Remark                             |
|------------------|--------|----------|-------------------------------|--------|------------------------------------|
| token            | header | no       | [access token](#token)        |        | Permission:`blocked_devices_write` |
| id               | params | no       | text                          |        |                                    |
| expiry_timestamp | body   | yes      | timestamp                     |        |                                    |
| reporter_id      | body   | yes      | text                          |        |                                    |
| victim_id        | body   | yes      | text                          |        |                                    |
| remark           | body   | yes      | text                          |        |                                    |
##### Sample output
```json
{
    "blocked_device_id": "zrP3DqaM", 
    "create_timestamp": "2016-03-19T09:18:57.337Z", 
    "expiry_timestamp": "2016-03-19T09:18:57.524Z", 
    "remark": "description", 
    "reporter_id": "N9KHd2pj", 
    "victim_id": "2YmrRHa6"
}
```

#### `DELETE /blocked_devices/:id`
##### Input parameters
| Param            | Where  | Optional | Type                          | Sample | Remark                             |
|------------------|--------|----------|-------------------------------|--------|------------------------------------|
| token            | header | no       | [access token](#token)        |        | Permission:`blocked_devices_write` |
| id               | params | no       | text                          |        |                                    |
##### Sample output
```json
{
    "blocked_device_id": "zrP3DqaM", 
    "create_timestamp": "2016-03-19T09:18:57.337Z", 
    "expiry_timestamp": "2016-03-19T09:18:57.524Z", 
    "remark": "description", 
    "reporter_id": "N9KHd2pj", 
    "victim_id": "2YmrRHa6"
}
```

### `blood_types.js`
#### `GET /blood_types/`
##### Input parameters
| Param            | Where  | Optional | Type                          | Sample | Remark                        |
|------------------|--------|----------|-------------------------------|--------|-------------------------------|
| token            | header | no       | [access token](#token)        |        | Permission:`blood_types_read` |
| blood_type       | query  | yes      | text                          |        |                               |
| offset           | query  | yes      | integer                       |        |                               |
| sort_by          | query  | yes      | integer                       |        |                               |
| limit            | query  | yes      | integer                       |        |                               |
##### Sample output
```json
[
    {
        "blood_type": "A", 
        "blood_type_id": "qC1dhqPs"
    }, 
    {
        "blood_type": "B", 
        "blood_type_id": "3MYYrhNy"
    }, 
    {
        "blood_type": "AB", 
        "blood_type_id": "gArn5pJf"
    }, 
    {
        "blood_type": "O", 
        "blood_type_id": "88kaUwGZ"
    }
]
```

#### `GET /blood_types/:id`
##### Input parameters
| Param            | Where  | Optional | Type                          | Sample | Remark                        |
|------------------|--------|----------|-------------------------------|--------|-------------------------------|
| token            | header | no       | [access token](#token)        |        | Permission:`blood_types_read` |
| id               | params | no       | text                          |        |                               |
##### Sample output
```json
{
    "blood_type": "O", 
    "blood_type_id": "88kaUwGZ"
}
```

#### `PUT /blood_types/:id`
##### Input parameters
| Param            | Where  | Optional | Type                          | Sample | Remark                         |
|------------------|--------|----------|-------------------------------|--------|--------------------------------|
| token            | header | no       | [access token](#token)        |        | Permission:`blood_types_write` |
| id               | params | no       | text                          |        |                                |
| blood_type       | body   | no       | text                          |        |                                |
##### Sample output
```json
{
    "blood_type": "O", 
    "blood_type_id": "88kaUwGZ"
}
```

#### `POST /blood_types/`
##### Input parameters
| Param            | Where  | Optional | Type                          | Sample | Remark                         |
|------------------|--------|----------|-------------------------------|--------|--------------------------------|
| token            | header | no       | [access token](#token)        |        | Permission:`blood_types_write` |
| blood_type       | body   | no       | text                          |        |                                |
##### Sample output
```json
{
    "blood_type": "O", 
    "blood_type_id": "88kaUwGZ"
}
```

#### `DELETE /blood_types/:id`
##### Input parameters
| Param            | Where  | Optional | Type                          | Sample | Remark                         |
|------------------|--------|----------|-------------------------------|--------|--------------------------------|
| token            | header | no       | [access token](#token)        |        | Permission:`blood_types_write` |
| id               | params | no       | text                          |        |                                |
##### Sample output
```json
{
    "blood_type": "O", 
    "blood_type_id": "88kaUwGZ"
}
```

### `clinics.js`
#### `GET /clinics/` (A)
##### Input parameters
| Param            | Where  | Optional | Type                          | Sample | Remark                         |
|------------------|--------|----------|-------------------------------|--------|--------------------------------|
| token            | header | no       | [access token](#token)        |        | Permission:`clinics_read`      |
##### Sample output
```json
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
#### `GET /clinics/` (B)
##### Input parameters
##### Sample output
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

### `comments.js`

### `countries.js`

### `document_types.js`

### `emergency_contacts.js`

### `genders.js`

### `keywords.js`

### `medication_variants.js`

### `medications.js`

### `notifications.js`

### `pharmacies.js`

### `prescriptions.js`

### `related_data.js`

### `relationships.js`

### `suitcases.js`

### `triages.js`

### `visits.js`


## By meaning

| Task                                                             | [HTTPie](https://github.com/jkbrzt/httpie)                   | URL                                                | Remark |
|------------------------------------------------------------------|--------------------------------------------------------------|----------------------------------------------------|--------|
| Login                                                            |                                                              |                                                    |        |
| Get the list of post-triage station patients from a clinic       | `http .../v2/patient/ token==1 next_station==1 clinic_id==2` | .../v2/patient/?token=1&next_station=1&clinic_id=2 |        |
| Get the list of pre-consultation station patients from a clinic  | `http .../v2/patient/ token==1 next_station==1 clinic_id==2` | .../v2/patient/?token=1&next_station=1&clinic_id=2 |        |
| Get the list of all patients from a clinic                       | `http .../patient/ token==1 clinic_id==2`                    | .../v2/patient/?token=1&clinic_id=2                |        |
| Get the list of post-consultation station patients from a clinic | `http .../patient/ token==1 next_station==2 clinic_id==2`    | .../v2/patient/?token=1&next_station=2&clinic_id=2 |        |
| Get the list of pre-pharmacy patients from a clinic              | `http .../patient/ token==1 next_station==2 clinic_id==2`    | .../v2/patient/?token=1&next_station=2&clinic_id=2 |        |
| Get the list of all of today's patients from a clinic            |                                                              |                                                    |        |
| Get the list of blood types                                      | `http .../v2/blood_types/ token:1`                           | .../v2/blood_types/                                |        |
| Get a blood type by id                                           | `http .../v2/blood_types/1 token:1`                          | .../v2/blood_types/                                |        |
| Edit a bloog type by id                                          | `http PUT .../v2/blood_types/1 token:1 blood_type=O2`        | .../v2/blood_types/                                |        |
| Add a new blood type                                             | `http POST .../v2/blood_types/ token:1 blood_type=Z`         | .../v2/blood_types/                                |        |
| Delete a blood type by id                                        | TBC                                                          |                                                    |        |
| Get the list of visits                                           | TBC                                                          |                                                    |        |
| Add a new visits                                                 | TBC                                                          |                                                    |        |
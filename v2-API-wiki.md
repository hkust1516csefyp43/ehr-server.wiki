How to access it
=========================

| Environment                                              | HTTP  | Host                      | Port | Remark         |
|----------------------------------------------------------|-------|---------------------------|------|----------------|
| [Production@Heroku]()                                    | https | one2one.herokuapp.com     | N/A  | Not yet deploy |
| [Demo/Development@Heroku](https://ehr-api.herokuapp.com) | https | ehr-api.herokuapp.com     | N/A  | Auto deploy from branch `master` |
| [Testing@Heroku](https://ehr-testing.herokuapp.com)      | https | ehr-testing.herokuapp.com | N/A  | Auto deploy from branch `louis-november` |
| [Local@WebStorm](http://localhost:3000)                  | http  | localhost                 | 3000 |                |
| Raspberry Pi                                             | http  | 192.168.0.194             | 3000 | Manually set on the Pi during initialization |

# Useful tools

## Testing

### Postman
This Chrome app allows us to easily make complicated API calls without the need to remember to all parameter, headers, etc. Go to Chrome Web Store and download it, login to our account and enjoy.

For other users, we have prepared a `EHRv2.json.postman_collection` file in the `other` folder that you can just import to Postman. But you will need to define the environment yourself. To learn how to import, click [here](https://www.getpostman.com/docs/collections); to learn how to create/edit/delete environment, click [here](EHRv2.json.postman_collection). 

### JMeter
This is basically a super charged version of Postman. Not only does it allows making API calls with multiple threads and in loop, you can also write codes to make do further checking (i.e. Assertion). You can write your own codes to check if the response is not only available but also valid. It is already available in our Google drive folder. 

For other users, you can find the file `???` in the `other` folder as well, and you will also need to define your own environment as well. 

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
jshint v1/            #check every *.js file in folder "v1"
jshint database.js    #just check that file
```

#### PgSanity

[GitHub Page](https://github.com/markdrago/pgsanity)

Usage: Find errors in PostgreSQL *.sql file

Installation: [Link to installation guide]()

## Random tips

- NEVER use `sudo npm install -save XXX`. It alters the permission of package.json and mess everything up, and I will have to deal with it 😑.

## Data format

### text
- See the document of `text` from [PostgreSQL](http://www.postgresql.org/docs/current/static/datatype-character.html)

### smallint
- See the document of `smallint` from [PostgreSQL](http://www.postgresql.org/docs/current/static/datatype-numeric.html)

### integer
- See the document of `integer` from [PostgreSQL](http://www.postgresql.org/docs/current/static/datatype-numeric.html)

### real
- See the document of `real` from [PostgreSQL](http://www.postgresql.org/docs/current/static/datatype-numeric.html)

### boolean
- See the document of `boolean` from [PostgreSQL](http://www.postgresql.org/docs/current/static/datatype-boolean.html)

### timestamp
- See the document of `timestamp [ (p) ] with time zone` from [PostgreSQL](http://www.postgresql.org/docs/current/static/datatype-datetime.html) 

### password
- `text` in PostgreSQL
- Minimal length is 4 characters

### email
- `text` in PostgreSQL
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
- `smallint` in PostgreSQL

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

<!-- ## List of permissions -->

TODO

Detail
==================
<!--
## By meaning

| Task                                                                                  | [HTTPie](https://github.com/jkbrzt/httpie)                   | URL                                                | Remark |
|---------------------------------------------------------------------------------------|--------------------------------------------------------------|----------------------------------------------------|--------|
| Get a list of clinics before login                                                    |                                                              |                                                    |        |
| Login                                                                                 |                                                              |                                                    |        |
| [Get the list of post-triage station patients from a clinic](#get-patients`)          | `http .../v2/patient/ token==1 next_station==1 clinic_id==2` | .../v2/patient/?token=1&next_station=1&clinic_id=2 |        |
| [Get the list of pre-consultation station patients from a clinic](#get-patients`)     | `http .../v2/patient/ token==1 next_station==1 clinic_id==2` | .../v2/patient/?token=1&next_station=1&clinic_id=2 |        |
| [Get the list of all patients from a clinic](#get-patients`)                          | `http .../patient/ token==1 clinic_id==2`                    | .../v2/patient/?token=1&clinic_id=2                |        |
| [Get the list of post-consultation station patients from a clinic](#get-patients`)    | `http .../patient/ token==1 next_station==2 clinic_id==2`    | .../v2/patient/?token=1&next_station=2&clinic_id=2 |        |
| [Get the list of pre-pharmacy patients from a clinic](#get-patients`)                 | `http .../patient/ token==1 next_station==2 clinic_id==2`    | .../v2/patient/?token=1&next_station=2&clinic_id=2 |        |
| [Get the list of all of today's patients from a clinic](#get-patients`)               |                                                              |                                                    |        |
| [Get the list of blood types](#get-blood_types`)                                      | `http .../v2/blood_types/ token:1`                           | .../v2/blood_types/                                |        |
| Get a blood type by id                                                                | `http .../v2/blood_types/1 token:1`                          | .../v2/blood_types/                                |        |
| Edit a bloog type by id                                                               | `http PUT .../v2/blood_types/1 token:1 blood_type=O2`        | .../v2/blood_types/                                |        |
| Add a new blood type                                                                  | `http POST .../v2/blood_types/ token:1 blood_type=Z`         | .../v2/blood_types/                                |        |
| Delete a blood type by id                                                             |                                                              |                                                    |        |
| Get the list of visits                                                                |                                                              |                                                    |        |
| Add a new visits                                                                      |                                                              |                                                    |        |

## By files
-->

### `attachments.js`
#### `GET /attachments/`
##### Input parameters
| Param            | Where  | Optional | Type                          | Sample | Remark                            |
|------------------|--------|----------|-------------------------------|--------|-----------------------------------|
| token            | header | no       | [access token](#token)        |        | Permission:`attachments_read`     |
| cloudinary_url   | query  | yes      | [text](#text)                 |        |                                   |
| file_name        | query  | yes      | [text](#text)                 |        |                                   |
| user_id          | query  | yes      | [text](#text)                 |        |                                   |
| offset           | query  | yes      | [integer](#integer)           |        |                                   |
| sort_by          | query  | yes      | [integer](#integer)           |        |                                   |
| limit            | query  | yes      | [integer](#integer)           |        |                                   |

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
| id               | params | no       | [text](#text)                 |        |                                   |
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
| cloudinary_url   | body   | yes      | [text](#text)                 |        |                                   |
| file_name        | body   | yes      | [text](#text)                 |        |                                   |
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
| id               | params | no       | [text](#text)                 |        |                                   |
| cloudinary_url   | body   | yes      | [text](#text)                 |        |                                   |
| file_name        | body   | yes      | [text](#text)                 |        |                                   |
| user_id          | body   | yes      | [text](#text)                 |        |                                   |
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
| id               | params | no       | [text](#text)                 |        |                                   |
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
| expiry_timestamp | query  | yes      | [timestamp](#timestamp)       |        |                                   |
| reporter_id      | query  | yes      | [text](#text)                 |        |                                   |
| victim_id        | query  | yes      | [text](#text)                 |        |                                   |
| remark           | query  | yes      | [text](#text)                 |        | Don't have to be exact            |
| offset           | query  | yes      | [integer](#integer)           |        |                                   |
| sort_by          | query  | yes      | [integer](#integer)           |        |                                   |
| limit            | query  | yes      | [integer](#integer)           |        |                                   |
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
| id               | params | no       | [text](#text)                 |        |                                   |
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
| expiry_timestamp | body   | yes      | [timestamp](#timestamp)       |        |                                    |
| reporter_id      | body   | no       | [text](#text)                 |        |                                    |
| victim_id        | body   | no       | [text](#text)                 |        |                                    |
| remark           | body   | yes      | [text](#text)                 |        |                                    |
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
| id               | params | no       | [text](#text)                 |        |                                    |
| expiry_timestamp | body   | yes      | [timestamp](#timestamp)       |        |                                    |
| reporter_id      | body   | yes      | [text](#text)                 |        |                                    |
| victim_id        | body   | yes      | [text](#text)                 |        |                                    |
| remark           | body   | yes      | [text](#text)                 |        |                                    |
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
| id               | params | no       | [text](#text)                 |        |                                    |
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
| blood_type       | query  | yes      | [text](#text)                 |        |                               |
| offset           | query  | yes      | [integer](#integer)           |        |                               |
| sort_by          | query  | yes      | [integer](#integer)           |        |                               |
| limit            | query  | yes      | [integer](#integer)           |        |                               |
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
| id               | params | no       | [text](#text)                 |        |                               |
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
| id               | params | no       | [text](#text)                 |        |                                |
| blood_type       | body   | no       | [text](#text)                 |        |                                |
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
| blood_type       | body   | no       | [text](#text)                 |        |                                |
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
| id               | params | no       | [text](#text)                 |        |                                |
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
None
##### Sample output
```json
[
    {
        "clinic_id": "vspTs1URbrwZ9bNd", 
        "english_name": "House Above Water"
    },
    {
        "clinic_id": "wwxGFHvhwVnWkT4t", 
        "english_name": "Banteay Slaek"
    }, 
    {
        "clinic_id": "dFVFzcq1Asde6gGh", 
        "english_name": "Happy Clinic"
    }
]
```
#### `GET /clinics/` (B)
##### Input parameters
| Param            | Where  | Optional | Type                          | Sample | Remark                         |
|------------------|--------|----------|-------------------------------|--------|--------------------------------|
| token            | header | no       | [access token](#token)        |        | Permission:`clinics_read`      |
| country_id       | query  | yes      | [text](#text)                 |        |                                |
| is_active        | query  | yes      | [boolean](#boolean)           |        |                                |
| english_name     | query  | yes      | [text](#text)                 |        |                                |
| native_name      | query  | yes      | [text](#text)                 |        |                                |
| latitude         | query  | yes      | [real](#real)                 |        |                                |
| longitude        | query  | yes      | [real](#real)                 |        |                                |
| create_timestamp | query  | yes      | [timestamp](#timestamp)       |        |                                |
| remark           | query  | yes      | [text](#text)                 |        |                                |
| is_global        | query  | yes      | [boolean                      |        |                                |
| suitcase_id      | query  | yes      | [text](#text)                 |        |                                |
| offset           | query  | yes      | [integer](#integer)           |        |                                |
| sort_by          | query  | yes      | [integer](#integer)           |        |                                |
| limit            | query  | yes      | [integer](#integer)           |        |                                |
##### Sample output
```json
[
    {
        "clinic_id": "vspTs1URbrwZ9bNd", 
        "country_id": "f2n4coiwebiufb", 
        "create_timestamp": "2016-03-10T10:59:54.868Z", 
        "english_name": "House Above Water", 
        "is_active": true, 
        "is_global": false, 
        "latitude": null, 
        "longitude": null, 
        "native_name": null, 
        "remark": null, 
        "suitcase_id": "Vexyrva62MAxpQsp"
    }, 
    {
        "clinic_id": "wwxGFHvhwVnWkT4t", 
        "country_id": "f2n4coiwebiufb", 
        "create_timestamp": "2016-03-10T10:59:54.868Z", 
        "english_name": "Banteay Slaek", 
        "is_active": false, 
        "is_global": false, 
        "latitude": null, 
        "longitude": null, 
        "native_name": null, 
        "remark": null, 
        "suitcase_id": "CgAUXEa4y3NWZGf2"
    }, 
    {
        "clinic_id": "dFVFzcq1Asde6gGh", 
        "country_id": "f2n4coiwebiufb", 
        "create_timestamp": "2016-03-10T10:59:54.868Z", 
        "english_name": "Happy Clinic", 
        "is_active": false, 
        "is_global": true, 
        "latitude": null, 
        "longitude": null, 
        "native_name": null, 
        "remark": null, 
        "suitcase_id": "CgAUXEa4y3NWZGf2"
    }
]
```

#### `GET /clinics/:id`
##### Input parameters
| Param            | Where  | Optional | Type                          | Sample | Remark                         |
|------------------|--------|----------|-------------------------------|--------|--------------------------------|
| token            | header | no       | [access token](#token)        |        | Permission:`clinics_read`      |
| id               | params | no       | [text](#text)                 |        |                                |
##### Sample output
```json
{
    "clinic_id": "dFVFzcq1Asde6gGh", 
    "country_id": "f2n4coiwebiufb", 
    "create_timestamp": "2016-03-10T10:59:54.868Z", 
    "english_name": "Happy Clinic", 
    "is_active": false, 
    "is_global": true, 
    "latitude": null, 
    "longitude": null, 
    "native_name": null, 
    "remark": null, 
    "suitcase_id": "CgAUXEa4y3NWZGf2"
}
```
#### `POST /clinics/`
##### Input parameters
| Param            | Where  | Optional | Type                          | Sample | Remark                         |
|------------------|--------|----------|-------------------------------|--------|--------------------------------|
| token            | header | no       | [access token](#token)        |        | Permission:`clinics_write`     |
| country_id       | body   | yes      | [text](#text)                 |        |                                |
| is_active        | body   | no       | [boolean](#boolean)           |        |                                |
| english_name     | body   | no       | [text](#text)                 |        |                                |
| native_name      | body   | yes      | [text](#text)                 |        |                                |
| latitude         | body   | yes      | [real](#real)                 |        |                                |
| longitude        | body   | yes      | [real](#real)                 |        |                                |
| create_timestamp | body   | yes      | [timestamp](#timestamp)       |        |                                |
| remark           | body   | yes      | [text](#text)                 |        |                                |
| is_global        | body   | no       | [boolean](#boolean)           |        |                                |
| suitcase_id      | body   | yes      | [text](#text)                 |        |                                |
##### Sample output
```json
{
    "clinic_id": "dFVFzcq1Asde6gGh", 
    "country_id": "f2n4coiwebiufb", 
    "create_timestamp": "2016-03-10T10:59:54.868Z", 
    "english_name": "Happy Clinic", 
    "is_active": false, 
    "is_global": true, 
    "latitude": null, 
    "longitude": null, 
    "native_name": null, 
    "remark": null, 
    "suitcase_id": "CgAUXEa4y3NWZGf2"
}
```

#### `PUT /clinics/:id`
##### Input parameters
| Param            | Where  | Optional | Type                          | Sample | Remark                         |
|------------------|--------|----------|-------------------------------|--------|--------------------------------|
| token            | header | no       | [access token](#token)        |        | Permission:`clinics_write`     |
| country_id       | body   | yes      | [text](#text)                 |        |                                |
| is_active        | body   | yes      | [boolean](#boolean)           |        |                                |
| english_name     | body   | yes      | [text](#text)                 |        |                                |
| native_name      | body   | yes      | [text](#text)                 |        |                                |
| latitude         | body   | yes      | [real](#real)                 |        |                                |
| longitude        | body   | yes      | [real](#real)                 |        |                                |
| create_timestamp | body   | yes      | [timestamp](#timestamp)       |        |                                |
| remark           | body   | yes      | [text](#text)                 |        |                                |
| is_global        | body   | yes      | [boolean](#boolean)           |        |                                |
| suitcase_id      | body   | yes      | [text](#text)                 |        |                                |
##### Sample output
```json
{
    "clinic_id": "dFVFzcq1Asde6gGh", 
    "country_id": "f2n4coiwebiufb", 
    "create_timestamp": "2016-03-10T10:59:54.868Z", 
    "english_name": "Happy Clinic", 
    "is_active": false, 
    "is_global": true, 
    "latitude": null, 
    "longitude": null, 
    "native_name": null, 
    "remark": null, 
    "suitcase_id": "CgAUXEa4y3NWZGf2"
}
```

#### `DELETE /clinics/:id`
##### Input parameters
| Param            | Where  | Optional | Type                          | Sample | Remark                         |
|------------------|--------|----------|-------------------------------|--------|--------------------------------|
| token            | header | no       | [access token](#token)        |        | Permission:`clinics_write`     |
| id               | params | no       | [text](#text)                 |        |                                |
##### Sample output
```json
{
    "clinic_id": "dFVFzcq1Asde6gGh", 
    "country_id": "f2n4coiwebiufb", 
    "create_timestamp": "2016-03-10T10:59:54.868Z", 
    "english_name": "Happy Clinic", 
    "is_active": false, 
    "is_global": true, 
    "latitude": null, 
    "longitude": null, 
    "native_name": null, 
    "remark": null, 
    "suitcase_id": "CgAUXEa4y3NWZGf2"
}
```

### `comments.js`
#### `GET /comments/:vid`
##### Input parameters
| Param            | Where  | Optional | Type                          | Sample | Remark                         |
|------------------|--------|----------|-------------------------------|--------|--------------------------------|
| token            | header | no       | [access token](#token)        |        | Permission:`comments_read`     |
| vid              | params | no       | [text](#text)                 |        | a `visit_id`, and it will return all comments of this particular visit |
##### Sample output
```json
[
    {
        "comment": "Comment 1", 
        "comment_id": "eqq2wtgKawFHTykW", 
        "create_timestamp": "2016-03-10T11:01:55.054Z", 
        "user_id": "1vUHZSpr1VdzX5EB", 
        "visit_id": "YWUmsMen63gYPVw2"
    }, 
    {
        "comment": "Comment 2", 
        "comment_id": "cD5S94JrFtUZ1xdv", 
        "create_timestamp": "2016-03-10T11:02:15.821Z", 
        "user_id": "8E5cHe1YUWyMjXdK", 
        "visit_id": "YWUmsMen63gYPVw2"
    }
]
```
#### `POST /comments/:vid`
##### Input parameters
| Param            | Where  | Optional | Type                          | Sample | Remark                         |
|------------------|--------|----------|-------------------------------|--------|--------------------------------|
| token            | header | no       | [access token](#token)        |        | Permission:`comments_read`     |
| vid              | params | no       | [text](#text)                 |        |                                |
| comment          | body   | no       | [text](#text)                 |        |                                |
##### Sample output
```json
{
    "comment": "Comment 1", 
    "comment_id": "eqq2wtgKawFHTykW", 
    "create_timestamp": "2016-03-10T11:01:55.054Z", 
    "user_id": "1vUHZSpr1VdzX5EB", 
    "visit_id": "YWUmsMen63gYPVw2"
}
```
#### `DELETE /comments/:id`
##### Input parameters
| Param            | Where  | Optional | Type                          | Sample | Remark                         |
|------------------|--------|----------|-------------------------------|--------|--------------------------------|
| token            | header | no       | [access token](#token)        |        | Permission:`comments_read`     |
| id               | params | no       | [text](#text)                 |        |                                |
##### Sample output
```json
{
    "comment": "Comment 1", 
    "comment_id": "eqq2wtgKawFHTykW", 
    "create_timestamp": "2016-03-10T11:01:55.054Z", 
    "user_id": "1vUHZSpr1VdzX5EB", 
    "visit_id": "YWUmsMen63gYPVw2"
}
```

### `countries.js`
#### `GET /countries/`
##### Input parameters
| Param               | Where  | Optional | Type                          | Sample | Remark                         |
|---------------------|--------|----------|-------------------------------|--------|--------------------------------|
| token               | header | no       | [access token](#token)        |        | Permission:`countries_read`    |
| english_name        | query  | yes      | [text](#text)                 |        |                                |
| native_name         | query  | yes      | [text](#text)                 |        |                                |
| phone_country_code  | query  | yes      | [integer](#integer)           |        |                                |
| phone_number_syntax | query  | yes      | [text](#text)                 |        |                                |
| emoji               | query  | yes      | [text](#text)                 |        |                                |
| offset              | query  | yes      | [integer](#integer)           |        |                                |
| sort_by             | query  | yes      | [integer](#integer)           |        |                                |
| limit               | query  | yes      | [integer](#integer)           |        |                                |

##### Sample output
```json
[
    {
        "country_id": "7QUXv1bG2r2NByRx", 
        "create_timestamp": "2016-03-10T10:07:59.766Z", 
        "emoji": "🇭🇰", 
        "english_name": "Hong Kong", 
        "native_name": "香港", 
        "phone_country_code": 852, 
        "phone_number_syntax": "dddddddd"
    },
    {
        "country_id": "f2n4coiwebiufb", 
        "create_timestamp": "2016-03-07T14:58:41.447Z", 
        "emoji": "🇰🇭", 
        "english_name": "Cambodia", 
        "native_name": "កម្ពុជា", 
        "phone_country_code": 855, 
        "phone_number_syntax": "dddddddddd"
    }
]
```

#### `GET /countries/:id`
##### Input parameters
| Param               | Where  | Optional | Type                          | Sample | Remark                         |
|---------------------|--------|----------|-------------------------------|--------|--------------------------------|
| token               | header | no       | [access token](#token)        |        | Permission:`countries_read`    |
| id                  | params | no       | [text](#text)                 |        |                                |

##### Sample output
```json
{
    "country_id": "7QUXv1bG2r2NByRx", 
    "create_timestamp": "2016-03-10T10:07:59.766Z", 
    "emoji": "🇭🇰", 
    "english_name": "Hong Kong", 
    "native_name": "香港", 
    "phone_country_code": 852, 
    "phone_number_syntax": "dddddddd"
}
```

#### `POST /countries/`##### Input parameters
| Param               | Where  | Optional | Type                          | Sample | Remark                         |
|---------------------|--------|----------|-------------------------------|--------|--------------------------------|
| token               | header | no       | [access token](#token)        |        | Permission:`countries_write`   |
| english_name        | body   | no       | [text](#text)                 |        |                                |
| native_name         | body   | yes      | [text](#text)                 |        |                                |
| phone_country_code  | body   | yes      | [integer](#integer)           |        |                                |
| phone_number_syntax | body   | yes      | [text](#text)                 |        |                                |
| emoji               | body   | yes      | [text](#text)                 |        |                                |

##### Sample output
```json
{
    "country_id": "f2n4coiwebiufb", 
    "create_timestamp": "2016-03-07T14:58:41.447Z", 
    "emoji": "🇰🇭", 
    "english_name": "Cambodia", 
    "native_name": "កម្ពុជា", 
    "phone_country_code": 855, 
    "phone_number_syntax": "dddddddddd"
}
```

#### `PUT /countries/:id`
| Param               | Where  | Optional | Type                          | Sample | Remark                         |
|---------------------|--------|----------|-------------------------------|--------|--------------------------------|
| token               | header | no       | [access token](#token)        |        | Permission:`countries_write`   |
| english_name        | body   | yes      | [text](#text)                 |        |                                |
| native_name         | body   | yes      | [text](#text)                 |        |                                |
| phone_country_code  | body   | yes      | [integer](#integer)           |        |                                |
| phone_number_syntax | body   | yes      | [text](#text)                 |        |                                |
| emoji               | body   | yes      | [text](#text)                 |        |                                |

##### Sample output
```json
{
    "country_id": "f2n4coiwebiufb", 
    "create_timestamp": "2016-03-07T14:58:41.447Z", 
    "emoji": "🇰🇭", 
    "english_name": "Cambodia", 
    "native_name": "កម្ពុជា", 
    "phone_country_code": 855, 
    "phone_number_syntax": "dddddddddd"
}
```

#### `DELETE /countries/:id`
##### Input parameters
| Param               | Where  | Optional | Type                          | Sample | Remark                         |
|---------------------|--------|----------|-------------------------------|--------|--------------------------------|
| token               | header | no       | [access token](#token)        |        | Permission:`countries_write`   |
| id                  | params | no       | [text](#text)                 |        |                                |

##### Sample output
```json
{
    "country_id": "7QUXv1bG2r2NByRx", 
    "create_timestamp": "2016-03-10T10:07:59.766Z", 
    "emoji": "🇭🇰", 
    "english_name": "Hong Kong", 
    "native_name": "香港", 
    "phone_country_code": 852, 
    "phone_number_syntax": "dddddddd"
}
```

<!-- Not enough time 😅
### `document_types.js`
#### ``
-->

<!-- Not enough time 😅
### `emergency_contacts.js`
#### ``
-->

<!-- Not enough time 😅
### `genders.js`
#### `GET /genders/`
#### `POST /genders/`
#### `PUT /genders/:id`
#### `DELETE /genders/:id`
-->

### `keywords.js`
#### `GET /keywords/`
##### Input parameters
| Param                | Where  | Optional | Type                   | Sample | Remark                       |
|----------------------|--------|----------|------------------------|--------|------------------------------|
| token                | header | no       | [access token](#token) |        | Permission:`keywords_read`   |
| advice               | query  | yes      | [boolean](#boolean)    |        |                              |
| allergen             | query  | yes      | [boolean](#boolean)    |        |                              |
| chief_complain       | query  | yes      | [boolean](#boolean)    |        |                              |
| diagnosis            | query  | yes      | [boolean](#boolean)    |        |                              |
| education            | query  | yes      | [boolean](#boolean)    |        |                              |
| follow_up            | query  | yes      | [boolean](#boolean)    |        |                              |
| general              | query  | yes      | [boolean](#boolean)    |        |                              |
| investigation        | query  | yes      | [boolean](#boolean)    |        |                              |
| keyword              | query  | yes      | [boolean](#boolean)    |        |                              |
| keyword_id           | query  | yes      | [boolean](#boolean)    |        |                              |
| marital_status       | query  | yes      | [boolean](#boolean)    |        |                              |
| medication_form      | query  | yes      | [boolean](#boolean)    |        |                              |
| medication_frequency | query  | yes      | [boolean](#boolean)    |        |                              |
| medication_route     | query  | yes      | [boolean](#boolean)    |        |                              |
| relationship_type    | query  | yes      | [boolean](#boolean)    |        |                              |
| screening            | query  | yes      | [boolean](#boolean)    |        |                              |
| unit                 | query  | yes      | [boolean](#boolean)    |        |                              |

##### Sample output
```json
[
    {
        "advice": false, 
        "allergen": false, 
        "chief_complain": true, 
        "diagnosis": false, 
        "education": false, 
        "follow_up": false, 
        "general": false, 
        "investigation": false, 
        "keyword": "Insomnia", 
        "keyword_id": "rahB702jTC3B3Htb", 
        "marital_status": false, 
        "medication_form": false, 
        "medication_frequency": false, 
        "medication_route": false, 
        "relationship_type": false, 
        "screening": false, 
        "unit": false
    }, 
    {
        "advice": false, 
        "allergen": false, 
        "chief_complain": true, 
        "diagnosis": false, 
        "education": false, 
        "follow_up": false, 
        "general": false, 
        "investigation": false, 
        "keyword": "Itchy rash", 
        "keyword_id": "TmKfPQ1MDqVH1RRL", 
        "marital_status": false, 
        "medication_form": false, 
        "medication_frequency": false, 
        "medication_route": false, 
        "relationship_type": false, 
        "screening": false, 
        "unit": false
    }
]
```

#### `GET /keywords/:id`
##### Input parameters
| Param                | Where  | Optional | Type                   | Sample | Remark                       |
|----------------------|--------|----------|------------------------|--------|------------------------------|
| token                | header | no       | [access token](#token) |        | Permission:`keywords_read`   |
| id                   | params | no       | [text](#text)          |        |                              |

##### Sample output
```json
{
    "advice": false, 
    "allergen": false, 
    "chief_complain": true, 
    "diagnosis": false, 
    "education": false, 
    "follow_up": false, 
    "general": false, 
    "investigation": false, 
    "keyword": "Insomnia", 
    "keyword_id": "rahB702jTC3B3Htb", 
    "marital_status": false, 
    "medication_form": false, 
    "medication_frequency": false, 
    "medication_route": false, 
    "relationship_type": false, 
    "screening": false, 
    "unit": false
}
```

#### `POST /keywords/`
##### Input parameters
| Param                | Where  | Optional | Type                   | Sample | Remark                       |
|----------------------|--------|----------|------------------------|--------|------------------------------|
| token                | header | no       | [access token](#token) |        | Permission:`keywords_write`  |
| advice               | body   | yes      | [boolean](#boolean)    |        |                              |
| allergen             | body   | yes      | [boolean](#boolean)    |        |                              |
| chief_complain       | body   | yes      | [boolean](#boolean)    |        |                              |
| diagnosis            | body   | yes      | [boolean](#boolean)    |        |                              |
| education            | body   | yes      | [boolean](#boolean)    |        |                              |
| follow_up            | body   | yes      | [boolean](#boolean)    |        |                              |
| general              | body   | yes      | [boolean](#boolean)    |        |                              |
| investigation        | body   | yes      | [boolean](#boolean)    |        |                              |
| keyword              | body   | yes      | [boolean](#boolean)    |        |                              |
| keyword_id           | body   | yes      | [boolean](#boolean)    |        |                              |
| marital_status       | body   | yes      | [boolean](#boolean)    |        |                              |
| medication_form      | body   | yes      | [boolean](#boolean)    |        |                              |
| medication_frequency | body   | yes      | [boolean](#boolean)    |        |                              |
| medication_route     | body   | yes      | [boolean](#boolean)    |        |                              |
| relationship_type    | body   | yes      | [boolean](#boolean)    |        |                              |
| screening            | body   | yes      | [boolean](#boolean)    |        |                              |
| unit                 | body   | yes      | [boolean](#boolean)    |        |                              |

##### Sample output
```json
{
    "advice": false, 
    "allergen": false, 
    "chief_complain": true, 
    "diagnosis": false, 
    "education": false, 
    "follow_up": false, 
    "general": false, 
    "investigation": false, 
    "keyword": "Insomnia", 
    "keyword_id": "rahB702jTC3B3Htb", 
    "marital_status": false, 
    "medication_form": false, 
    "medication_frequency": false, 
    "medication_route": false, 
    "relationship_type": false, 
    "screening": false, 
    "unit": false
}
```

#### `PUT /keywords/:id`
##### Input parameters
| Param                | Where  | Optional | Type                   | Sample | Remark                       |
|----------------------|--------|----------|------------------------|--------|------------------------------|
| token                | header | no       | [access token](#token) |        | Permission:`keywords_write`  |
| id                   | params | no       | [text](#text)          |        |                              |
| advice               | body   | yes      | [boolean](#boolean)    |        |                              |
| allergen             | body   | yes      | [boolean](#boolean)    |        |                              |
| chief_complain       | body   | yes      | [boolean](#boolean)    |        |                              |
| diagnosis            | body   | yes      | [boolean](#boolean)    |        |                              |
| education            | body   | yes      | [boolean](#boolean)    |        |                              |
| follow_up            | body   | yes      | [boolean](#boolean)    |        |                              |
| general              | body   | yes      | [boolean](#boolean)    |        |                              |
| investigation        | body   | yes      | [boolean](#boolean)    |        |                              |
| keyword              | body   | yes      | [boolean](#boolean)    |        |                              |
| keyword_id           | body   | yes      | [boolean](#boolean)    |        |                              |
| marital_status       | body   | yes      | [boolean](#boolean)    |        |                              |
| medication_form      | body   | yes      | [boolean](#boolean)    |        |                              |
| medication_frequency | body   | yes      | [boolean](#boolean)    |        |                              |
| medication_route     | body   | yes      | [boolean](#boolean)    |        |                              |
| relationship_type    | body   | yes      | [boolean](#boolean)    |        |                              |
| screening            | body   | yes      | [boolean](#boolean)    |        |                              |
| unit                 | body   | yes      | [boolean](#boolean)    |        |                              |

##### Sample output
```json
{
    "advice": false, 
    "allergen": false, 
    "chief_complain": true, 
    "diagnosis": false, 
    "education": false, 
    "follow_up": false, 
    "general": false, 
    "investigation": false, 
    "keyword": "Insomnia", 
    "keyword_id": "rahB702jTC3B3Htb", 
    "marital_status": false, 
    "medication_form": false, 
    "medication_frequency": false, 
    "medication_route": false, 
    "relationship_type": false, 
    "screening": false, 
    "unit": false
}
```

#### `DELETE /keywords/:id`
##### Input parameters
| Param                | Where  | Optional | Type                   | Sample | Remark                       |
|----------------------|--------|----------|------------------------|--------|------------------------------|
| token                | header | no       | [access token](#token) |        | Permission:`keywords_write`  |
| id                   | params | no       | [text](#text)          |        |                              |

##### Sample output
```json
{
    "advice": false, 
    "allergen": false, 
    "chief_complain": true, 
    "diagnosis": false, 
    "education": false, 
    "follow_up": false, 
    "general": false, 
    "investigation": false, 
    "keyword": "Insomnia", 
    "keyword_id": "rahB702jTC3B3Htb", 
    "marital_status": false, 
    "medication_form": false, 
    "medication_frequency": false, 
    "medication_route": false, 
    "relationship_type": false, 
    "screening": false, 
    "unit": false
}
```


### `medication_variants.js`
#### `GET /medication_variants/`
##### Input parameters
| Param                | Where  | Optional | Type                   | Sample | Remark                                |
|----------------------|--------|----------|------------------------|--------|---------------------------------------|
| token                | header | no       | [access token](#token) |        | Permission:`medication_variants_read` |
| name                 | query  | yes      | [text](#text)          |        |                                       |
| medication_id        | query  | yes      | [text](#text)          |        |                                       |
| strength             | query  | yes      | [text](#text)          |        |                                       |
| form                 | query  | yes      | [integer](#integer)    |        |                                       |
| stock                | query  | yes      | [integer](#integer)    |        |                                       |
| user_id              | query  | yes      | [text](#text)          |        |                                       |
| suitcase_id          | query  | yes      | [text](#text)          |        |                                       |
| offset               | query  | yes      | [integer](#integer)    |        |                                       |
| sort_by              | query  | yes      | [integer](#integer)    |        |                                       |
| limit                | query  | yes      | [integer](#integer)    |        |                                       |

##### Sample output
```json
[
    {
        "form": "tablet", 
        "medication_id": "CjcyensOwd9qObCp", 
        "medication_variant_id": "zJX87AgRv8qVPxSQ", 
        "name": "panadol", 
        "remark": null, 
        "stock": 1000, 
        "strength": "100", 
        "suitcase_id": "z7V49r8386Eq2Dcy", 
        "user_id": "aEZeqatyHD7exDMg"
    }, 
    {
        "form": "syrup", 
        "medication_id": "kEkcWZrz3u7HcFuf", 
        "medication_variant_id": "HJOZwRw5F92DzBCn", 
        "name": "orange flavour", 
        "remark": null, 
        "stock": 0, 
        "strength": "200", 
        "suitcase_id": "z7V49r8386Eq2Dcy", 
        "user_id": "bW3RzAPSeXpZbQ8z"
    }
]
```

#### `GET /medication_variants/:id`
##### Input parameters
| Param                | Where  | Optional | Type                   | Sample | Remark                                |
|----------------------|--------|----------|------------------------|--------|---------------------------------------|
| token                | header | no       | [access token](#token) |        | Permission:`medication_variants_read` |
| id                   | params | no       | [text](#text)          |        |                                       |

##### Sample output
```json
{
    "form": "syrup", 
    "medication_id": "kEkcWZrz3u7HcFuf", 
    "medication_variant_id": "HJOZwRw5F92DzBCn", 
    "name": "orange flavour", 
    "remark": null, 
    "stock": 0, 
    "strength": "200", 
    "suitcase_id": "z7V49r8386Eq2Dcy", 
    "user_id": "bW3RzAPSeXpZbQ8z"
}
```

#### `POST /medication_variants/`
##### Input parameters
| Param                | Where  | Optional | Type                   | Sample | Remark                                |
|----------------------|--------|----------|------------------------|--------|---------------------------------------|
| token                | header | no       | [access token](#token) |        | Permission:`medication_variants_write`|
| name                 | body   | yes      | [text](#text)          |        |                                       |
| medication_id        | body   | yes      | [text](#text)          |        |                                       |
| strength             | body   | yes      | [text](#text)          |        |                                       |
| form                 | body   | yes      | [integer](#integer)    |        |                                       |
| stock                | body   | yes      | [integer](#integer)    |        |                                       |
| user_id              | body   | yes      | [text](#text)          |        |                                       |
| suitcase_id          | body   | yes      | [text](#text)          |        |                                       |

##### Sample output
```json
```json
{
    "form": "syrup", 
    "medication_id": "kEkcWZrz3u7HcFuf", 
    "medication_variant_id": "HJOZwRw5F92DzBCn", 
    "name": "orange flavour", 
    "remark": null, 
    "stock": 0, 
    "strength": "200", 
    "suitcase_id": "z7V49r8386Eq2Dcy", 
    "user_id": "bW3RzAPSeXpZbQ8z"
}
```

#### `PUT /medication_variants/:id`
##### Input parameters
| Param                | Where  | Optional | Type                   | Sample | Remark                                |
|----------------------|--------|----------|------------------------|--------|---------------------------------------|
| token                | header | no       | [access token](#token) |        | Permission:`medication_variants_write` |
| id                   | params | no       | [text](#text)          |        |                                       |
| name                 | body   | yes      | [text](#text)          |        |                                       |
| medication_id        | body   | yes      | [text](#text)          |        |                                       |
| strength             | body   | yes      | [text](#text)          |        |                                       |
| form                 | body   | yes      | [integer](#integer)    |        |                                       |
| stock                | body   | yes      | [integer](#integer)    |        |                                       |
| user_id              | body   | yes      | [text](#text)          |        |                                       |
| suitcase_id          | body   | yes      | [text](#text)          |        |                                       |

##### Sample output
```json
{
    "form": "syrup", 
    "medication_id": "kEkcWZrz3u7HcFuf", 
    "medication_variant_id": "HJOZwRw5F92DzBCn", 
    "name": "orange flavour", 
    "remark": null, 
    "stock": 0, 
    "strength": "200", 
    "suitcase_id": "z7V49r8386Eq2Dcy", 
    "user_id": "bW3RzAPSeXpZbQ8z"
}
```

#### `DELETE /medication_variants/:id`
##### Input parameters
| Param                | Where  | Optional | Type                   | Sample | Remark                                |
|----------------------|--------|----------|------------------------|--------|---------------------------------------|
| token                | header | no       | [access token](#token) |        | Permission:`medication_variants_write` |
| id                   | params | no       | [text](#text)          |        |                                       |

##### Sample output
```json
{
    "form": "syrup", 
    "medication_id": "kEkcWZrz3u7HcFuf", 
    "medication_variant_id": "HJOZwRw5F92DzBCn", 
    "name": "orange flavour", 
    "remark": null, 
    "stock": 0, 
    "strength": "200", 
    "suitcase_id": "z7V49r8386Eq2Dcy", 
    "user_id": "bW3RzAPSeXpZbQ8z"
}
```

### `medications.js`
#### `GET /medications/`
##### Input parameters
| Param                | Where  | Optional | Type                   | Sample | Remark                                               |
|----------------------|--------|----------|------------------------|--------|------------------------------------------------------|
| token                | header | no       | [access token](#token) |        | Permission:`medication_variants_read`                |
| medication           | query  | yes      | [text](#text)          |        |                                                      |
| user_id              | query  | yes      | [text](#text)          |        |                                                      |
| suitcase_id          | query  | yes      | [text](#text)          |        | i.e. list of medications that exist in this suitcase |
| offset               | query  | yes      | [integer](#integer)    |        |                                                      |
| sort_by              | query  | yes      | [integer](#integer)    |        |                                                      |
| limit                | query  | yes      | [integer](#integer)    |        |                                                      |

##### Sample output
```json
[
    {
        "create_timestamp": "2016-03-20T02:45:35.900Z", 
        "medication": "paracetamol", 
        "medication_id": "sJK1mD0ZkBZVy30v", 
        "user_id": "QDcXMcPneSu6mF2f"
    }, 
    {
        "create_timestamp": "2016-03-20T02:45:33.535Z", 
        "medication": "Vitamin C", 
        "medication_id": "yra2LNkFa5bs2RXu", 
        "user_id": "deqq2Xre3J1DYmTu"
    }
]
```

#### `GET /medications/:id`
##### Input parameters
| Param                | Where  | Optional | Type                   | Sample | Remark                                               |
|----------------------|--------|----------|------------------------|--------|------------------------------------------------------|
| token                | header | no       | [access token](#token) |        | Permission:`medication_variants_read`                |
| id                   | params | no       | [text](#text)          |        |                                       |

##### Sample output
```json
{
    "create_timestamp": "2016-03-20T02:45:33.535Z", 
    "medication": "Vitamin C", 
    "medication_id": "yra2LNkFa5bs2RXu", 
    "user_id": "deqq2Xre3J1DYmTu"
}
```

#### `POST /medications/`
##### Input parameters
| Param                | Where  | Optional | Type                   | Sample | Remark                                               |
|----------------------|--------|----------|------------------------|--------|------------------------------------------------------|
| token                | header | no       | [access token](#token) |        | Permission:`medications_write`                |
| medication           | body   | yes      | [text](#text)          |        |                                                      |
| user_id              | body   | yes      | [text](#text)          |        |                                                      |
| suitcase_id          | body   | yes      | [text](#text)          |        |                                                      |
| offset               | body   | yes      | [integer](#integer)    |        |                                                      |
| sort_by              | body   | yes      | [integer](#integer)    |        |                                                      |
| limit                | body   | yes      | [integer](#integer)    |        |                                                      |

##### Sample output
```json
{
    "create_timestamp": "2016-03-20T02:45:33.535Z", 
    "medication": "Vitamin C", 
    "medication_id": "yra2LNkFa5bs2RXu", 
    "user_id": "deqq2Xre3J1DYmTu"
}
```

#### `PUT /medications/:id`
##### Input parameters
| Param                | Where  | Optional | Type                   | Sample | Remark                                               |
|----------------------|--------|----------|------------------------|--------|------------------------------------------------------|
| token                | header | no       | [access token](#token) |        | Permission:`medications_write`               |
| id                   | params | no       | [text](#text)          |        |                                                      |
| medication           | body   | yes      | [text](#text)          |        |                                                      |
| user_id              | body   | yes      | [text](#text)          |        |                                                      |
| suitcase_id          | body   | yes      | [text](#text)          |        |                                                      |
| offset               | body   | yes      | [integer](#integer)    |        |                                                      |
| sort_by              | body   | yes      | [integer](#integer)    |        |                                                      |
| limit                | body   | yes      | [integer](#integer)    |        |                                                      |

##### Sample output
```json
{
    "create_timestamp": "2016-03-20T02:45:33.535Z", 
    "medication": "Vitamin C", 
    "medication_id": "yra2LNkFa5bs2RXu", 
    "user_id": "deqq2Xre3J1DYmTu"
}
```

#### `DELETE /medications/:id`
##### Input parameters
| Param                | Where  | Optional | Type                   | Sample | Remark                                               |
|----------------------|--------|----------|------------------------|--------|------------------------------------------------------|
| token                | header | no       | [access token](#token) |        | Permission:`medications_write`                |
| id                   | params | no       | [text](#text)          |        |                                       |

##### Sample output
```json
{
    "create_timestamp": "2016-03-20T02:45:33.535Z", 
    "medication": "Vitamin C", 
    "medication_id": "yra2LNkFa5bs2RXu", 
    "user_id": "deqq2Xre3J1DYmTu"
}
```

<!-- Not enough time 😅
### `notifications.js`
#### `GET /notifications/`
#### `POST /notifications/`
#### `PUT /notifications/:id`
#### `DELETE /notifications/:id`
-->

### `pharmacies.js`
#### `GET /pharmacies/`
##### Input parameters
| Param                | Where  | Optional | Type                   | Sample | Remark                                |
|----------------------|--------|----------|------------------------|--------|---------------------------------------|
| token                | header | no       | [access token](#token) |        | Permission:`pharmacies_read` |
| visit_id             | query  | yes      | [text](#text)          |        |                                       |
| user_id              | query  | yes      | [text](#text)          |        |                                       |
| offset               | query  | yes      | [integer](#integer)    |        |                                       |
| sort_by              | query  | yes      | [integer](#integer)    |        |                                       |
| limit                | query  | yes      | [integer](#integer)    |        |                                       |

##### Sample output
```json
[
    {
        "pharmacy_id": "mP8nnWHymkbVVjdC", 
        "user_id": "21h1exmvejBwgXzC", 
        "visit_id": "pqgVe29vERyasCRu"
    }, 
    {
        "pharmacy_id": "b7cuQckuggJ6c99F", 
        "user_id": "21h1exmvejBwgXzC", 
        "visit_id": "MBj148ztk8QD46zK"
    }
]
```

#### `GET /pharmacies/:id`
##### Input parameters
| Param                | Where  | Optional | Type                   | Sample | Remark                                |
|----------------------|--------|----------|------------------------|--------|---------------------------------------|
| token                | header | no       | [access token](#token) |        | Permission:`pharmacies_read` |
| id                   | params | no       | [text](#text)          |        |                                       |

##### Sample output
```json
{
    "pharmacy_id": "b7cuQckuggJ6c99F", 
    "user_id": "21h1exmvejBwgXzC", 
    "visit_id": "MBj148ztk8QD46zK"
}
```

#### `POST /pharmacies/`
##### Input parameters
| Param                | Where  | Optional | Type                   | Sample | Remark                                |
|----------------------|--------|----------|------------------------|--------|---------------------------------------|
| token                | header | no       | [access token](#token) |        | Permission:`pharmacies_write` |
| visit_id             | body   | yes      | [text](#text)          |        |                                       |
| user_id              | body   | yes      | [text](#text)          |        |                                       |

##### Sample output
```json
{
    "pharmacy_id": "b7cuQckuggJ6c99F", 
    "user_id": "21h1exmvejBwgXzC", 
    "visit_id": "MBj148ztk8QD46zK"
}
```

#### `PUT /pharmacies/:id`
##### Input parameters
| Param                | Where  | Optional | Type                   | Sample | Remark                                |
|----------------------|--------|----------|------------------------|--------|---------------------------------------|
| token                | header | no       | [access token](#token) |        | Permission:`pharmacies_write` |
| id                   | params | no       | [text](#text)          |        |                                       |
| visit_id             | body   | yes      | [text](#text)          |        |                                       |
| user_id              | body   | yes      | [text](#text)          |        |                                       |

##### Sample output
```json
{
    "pharmacy_id": "b7cuQckuggJ6c99F", 
    "user_id": "21h1exmvejBwgXzC", 
    "visit_id": "MBj148ztk8QD46zK"
}
```

#### `DELETE /pharmacies/:id`
##### Input parameters
| Param                | Where  | Optional | Type                   | Sample | Remark                                |
|----------------------|--------|----------|------------------------|--------|---------------------------------------|
| token                | header | no       | [access token](#token) |        | Permission:`pharmacies_write` |
| id                   | params | no       | [text](#text)          |        |                                       |

##### Sample output
```json
{
    "pharmacy_id": "b7cuQckuggJ6c99F", 
    "user_id": "21h1exmvejBwgXzC", 
    "visit_id": "MBj148ztk8QD46zK"
}
```

### `prescriptions.js`
#### `GET /prescriptions/`
##### Input parameters
| Param                | Where  | Optional | Type                   | Sample | Remark                                |
|----------------------|--------|----------|------------------------|--------|---------------------------------------|
| token                | header | no       | [access token](#token) |        | Permission:`prescriptions_read` |
| consultation_id      | params | yes      | [text](#text)          |        |                                       |
| medication_id        | query  | yes      | [text](#text)          |        |                                       |
| visit_id             | query  | yes      | [text](#text)          |        |                                       |
| prescription_detail  | query  | yes      | [text](#text)          |        |                                       |
| offset               | query  | yes      | [integer](#integer)    |        |                                       |
| sort_by              | query  | yes      | [integer](#integer)    |        |                                       |
| limit                | query  | yes      | [integer](#integer)    |        |                                       |

##### Sample output
```json
[
    {
        "consultation_id": "ceawkchwkejlkcweuay78", 
        "medication_id": "rthfdW7M6TG214BZ", 
        "prescribed": false, 
        "prescription_detail": "1000 p.o. tid 4/7", 
        "prescription_id": "DN1MS4kMAg79Erpu"
    }, 
    {
        "consultation_id": "ceawkchwkejlkcweuay78", 
        "medication_id": "s2qvoWDxZXSTUFtY", 
        "prescribed": false, 
        "prescription_detail": "1000 p.o. tid 4/7", 
        "prescription_id": "CWg1FdBcr95pkq66"
    }
]
```

#### `GET /prescriptions/:id`
##### Input parameters
| Param                | Where  | Optional | Type                   | Sample | Remark                                |
|----------------------|--------|----------|------------------------|--------|---------------------------------------|
| token                | header | no       | [access token](#token) |        | Permission:`prescriptions_read` |
| id                   | params | no       | [text](#text)          |        |                                       |

##### Sample output
```json
{
    "consultation_id": "ceawkchwkejlkcweuay78", 
    "medication_id": "s2qvoWDxZXSTUFtY", 
    "prescribed": false, 
    "prescription_detail": "1000 p.o. tid 4/7", 
    "prescription_id": "CWg1FdBcr95pkq66"
}
```

#### `POST /prescriptions/`
##### Input parameters
| Param                | Where  | Optional | Type                   | Sample | Remark                                |
|----------------------|--------|----------|------------------------|--------|---------------------------------------|
| token                | header | no       | [access token](#token) |        | Permission:`prescriptions_write` |
| consultation_id      | body   | yes      | [text](#text)          |        |                                       |
| medication_id        | body   | yes      | [text](#text)          |        |                                       |
| visit_id             | body   | yes      | [text](#text)          |        |                                       |
| prescription_detail  | body   | yes      | [text](#text)          |        |                                       |

##### Sample output
```json
{
    "consultation_id": "ceawkchwkejlkcweuay78", 
    "medication_id": "s2qvoWDxZXSTUFtY", 
    "prescribed": false, 
    "prescription_detail": "1000 p.o. tid 4/7", 
    "prescription_id": "CWg1FdBcr95pkq66"
}
```

#### `PUT /prescriptions/:id`
##### Input parameters
| Param                | Where  | Optional | Type                   | Sample | Remark                                |
|----------------------|--------|----------|------------------------|--------|---------------------------------------|
| token                | header | no       | [access token](#token) |        | Permission:`prescriptions_write` |
| id                   | params | no       | [text](#text)          |        |                                       |
| consultation_id      | body   | yes      | [text](#text)          |        |                                       |
| medication_id        | body   | yes      | [text](#text)          |        |                                       |
| visit_id             | body   | yes      | [text](#text)          |        |                                       |
| prescription_detail  | body   | yes      | [text](#text)          |        |                                       |

##### Sample output
```json
{
    "consultation_id": "ceawkchwkejlkcweuay78", 
    "medication_id": "s2qvoWDxZXSTUFtY", 
    "prescribed": false, 
    "prescription_detail": "1000 p.o. tid 4/7", 
    "prescription_id": "CWg1FdBcr95pkq66"
}
```

#### `DELETE /prescriptions/:id`
##### Input parameters
| Param                | Where  | Optional | Type                   | Sample | Remark                                |
|----------------------|--------|----------|------------------------|--------|---------------------------------------|
| token                | header | no       | [access token](#token) |        | Permission:`prescriptions_write` |
| id                   | params | no       | [text](#text)          |        |                                       |

##### Sample output
```json
{
    "consultation_id": "ceawkchwkejlkcweuay78", 
    "medication_id": "s2qvoWDxZXSTUFtY", 
    "prescribed": false, 
    "prescription_detail": "1000 p.o. tid 4/7", 
    "prescription_id": "CWg1FdBcr95pkq66"
}
```

<!-- Not enough time 😅
### `related_data.js`
#### ``
-->

<!-- Not enough time 😅
### `relationships.js`
#### ``
-->

### `suitcases.js`
#### `GET /suitcases/`
##### Input parameters
| Param                | Where  | Optional | Type                   | Sample | Remark                                |
|----------------------|--------|----------|------------------------|--------|---------------------------------------|
| token                | header | no       | [access token](#token) |        | Permission:`suitcases_read` |
| name                 | query  | yes      | [text](#text)          |        |                                       |
| offset               | query  | yes      | [integer](#integer)    |        |                                       |
| sort_by              | query  | yes      | [integer](#integer)    |        |                                       |
| limit                | query  | yes      | [integer](#integer)    |        |                                       |


##### Sample output
```json
[
    {
        "suitcase_id": "yaP33FBck7YRPySu", 
        "suitcase_name": "Banteay Slerk"
    }, 
    {
        "suitcase_id": "ENTm36EJGxDw88bC", 
        "suitcase_name": "Cannal Side"
    }, 
    {
        "suitcase_id": "eQ3rx2vW6FnGvFCG", 
        "suitcase_name": "Clinic"
    }
]
```

#### `GET /suitcases/:id`
##### Input parameters
| Param                | Where  | Optional | Type                   | Sample | Remark                                |
|----------------------|--------|----------|------------------------|--------|---------------------------------------|
| token                | header | no       | [access token](#token) |        | Permission:`suitcases_read` |
| id                   | params | no       | [text](#text)          |        |                                       |

##### Sample output
```json
{
    "suitcase_id": "ENTm36EJGxDw88bC", 
    "suitcase_name": "Cannal Side"
}
```

#### `POST /suitcases/`
#### Input parameters
| Param                | Where  | Optional | Type                   | Sample | Remark                                |
|----------------------|--------|----------|------------------------|--------|---------------------------------------|
| token                | header | no       | [access token](#token) |        | Permission:`suitcases_write` |
| name  | body  | no      | [text](#text)          |        |                                       |

##### Sample output
```json
{
    "suitcase_id": "ENTm36EJGxDw88bC", 
    "suitcase_name": "Cannal Side"
}
```

#### `PUT /suitcases/:id`
#### Input parameters
| Param                | Where  | Optional | Type                   | Sample | Remark                                |
|----------------------|--------|----------|------------------------|--------|---------------------------------------|
| token                | header | no       | [access token](#token) |        | Permission:`suitcases_write` |
| id                   | params | no       | [text](#text)          |        |                                       |
| name  | body  | no      | [text](#text)          |        |                                       |

##### Sample output
```json
{
    "suitcase_id": "ENTm36EJGxDw88bC", 
    "suitcase_name": "Cannal Side"
}
```

#### `DELETE /suitcases/:id`
##### Input parameters
| Param                | Where  | Optional | Type                   | Sample | Remark                                |
|----------------------|--------|----------|------------------------|--------|---------------------------------------|
| token                | header | no       | [access token](#token) |        | Permission:`suitcases_write` |
| id                   | params | no       | [text](#text)          |        |                                       |

##### Sample output
```json
{
    "suitcase_id": "ENTm36EJGxDw88bC", 
    "suitcase_name": "Cannal Side"
}
```

### `triages.js`
#### `GET /triages/`
##### Input parameters
| Param                   | Where  | Optional | Type                   | Sample | Remark                    |
|-------------------------|--------|----------|------------------------|--------|---------------------------|
| token                   | header | no       | [access token](#token) |        | Permission:`triages_read` |
| chief_complains"        | query  | yes      | [text](#text)          |        |                           |
| diastolic"              | query  | yes      | [text](#text)          |        |                           |
| edited_in_consultation" | query  | yes      | [text](#text)          |        |                           |
| end_timestamp"          | query  | yes      | [text](#text)          |        |                           |
| head_circumference"     | query  | yes      | [text](#text)          |        |                           |
| heart_rate"             | query  | yes      | [text](#text)          |        |                           |
| height"                 | query  | yes      | [text](#text)          |        |                           |
| last_deworming_tablet"  | query  | yes      | [text](#text)          |        |                           |
| remark"                 | query  | yes      | [text](#text)          |        |                           |
| respiratory_rate"       | query  | yes      | [text](#text)          |        |                           |
| spo2"                   | query  | yes      | [text](#text)          |        |                           |
| start_timestamp"        | query  | yes      | [text](#text)          |        |                           |
| systolic"               | query  | yes      | [text](#text)          |        |                           |
| temperature"            | query  | yes      | [text](#text)          |        |                           |
| triage_id"              | query  | yes      | [text](#text)          |        |                           |
| user_id"                | query  | yes      | [text](#text)          |        |                           |
| visit_id"               | query  | yes      | [text](#text)          |        |                           |
| weight"                 | query  | yes      | [text](#text)          |        |                           |
| offset                  | query  | yes      | [integer](#integer)    |        |                           |
| sort_by                 | query  | yes      | [integer](#integer)    |        |                           |
| limit                   | query  | yes      | [integer](#integer)    |        |                           |

##### Sample output
```json
[
	{
        "chief_complains": null, 
        "diastolic": 123, 
        "edited_in_consultation": false, 
        "end_timestamp": "2016-04-11T10:18:54.255Z", 
        "head_circumference": null, 
        "heart_rate": null, 
        "height": null, 
        "last_deworming_tablet": null, 
        "remark": null, 
        "respiratory_rate": null, 
        "spo2": null, 
        "start_timestamp": "1994-04-07T21:09:31.481Z", 
        "systolic": 132, 
        "temperature": null, 
        "triage_id": "unl8QApPvoIydgGy", 
        "user_id": "9XfxvYX5Dfg6GC6t", 
        "visit_id": "VJBP5Zpt8GEs8Mci", 
        "weight": null
    }, 
    {
        "chief_complains": null, 
        "diastolic": null, 
        "edited_in_consultation": false, 
        "end_timestamp": "2016-04-11T06:00:22.084Z", 
        "head_circumference": null, 
        "heart_rate": null, 
        "height": null, 
        "last_deworming_tablet": null, 
        "remark": null, 
        "respiratory_rate": null, 
        "spo2": null, 
        "start_timestamp": "1994-04-07T21:09:31.481Z", 
        "systolic": null, 
        "temperature": null, 
        "triage_id": "vNonfPKZvPtmg4K7", 
        "user_id": "9XfxvYX5Dfg6GC6t", 
        "visit_id": "FgAbzGzMykIIL9Ug", 
        "weight": null
    }
]
```


#### `POST /triages/`
##### Input parameters
| Param                   | Where  | Optional | Type                   | Sample | Remark                    |
|-------------------------|--------|----------|------------------------|--------|---------------------------|
| token                   | header | no       | [access token](#token) |        | Permission:`triages_write` |
| chief_complains"        | body   | yes      | [text](#text)          |        |                           |
| diastolic"              | body   | yes      | [text](#text)          |        |                           |
| edited_in_consultation" | body   | yes      | [text](#text)          |        |                           |
| end_timestamp"          | body   | yes      | [text](#text)          |        |                           |
| head_circumference"     | body   | yes      | [text](#text)          |        |                           |
| heart_rate"             | body   | yes      | [text](#text)          |        |                           |
| height"                 | body   | yes      | [text](#text)          |        |                           |
| last_deworming_tablet"  | body   | yes      | [text](#text)          |        |                           |
| remark"                 | body   | yes      | [text](#text)          |        |                           |
| respiratory_rate"       | body   | yes      | [text](#text)          |        |                           |
| spo2"                   | body   | yes      | [text](#text)          |        |                           |
| start_timestamp"        | body   | yes      | [text](#text)          |        |                           |
| systolic"               | body   | yes      | [text](#text)          |        |                           |
| temperature"            | body   | yes      | [text](#text)          |        |                           |
| triage_id"              | body   | yes      | [text](#text)          |        |                           |
| user_id"                | body   | yes      | [text](#text)          |        |                           |
| visit_id"               | body   | yes      | [text](#text)          |        |                           |
| weight"                 | body   | yes      | [text](#text)          |        |                           |

##### Sample output
```json
{
    "chief_complains": null, 
    "diastolic": 123, 
    "edited_in_consultation": false, 
    "end_timestamp": "2016-04-11T10:18:54.255Z", 
    "head_circumference": null, 
    "heart_rate": null, 
    "height": null, 
    "last_deworming_tablet": null, 
    "remark": null, 
    "respiratory_rate": null, 
    "spo2": null, 
    "start_timestamp": "1994-04-07T21:09:31.481Z", 
    "systolic": 132, 
    "temperature": null, 
    "triage_id": "unl8QApPvoIydgGy", 
    "user_id": "9XfxvYX5Dfg6GC6t", 
    "visit_id": "VJBP5Zpt8GEs8Mci", 
    "weight": null
}
``` 
    

#### `PUT /triages/:id`
##### Input parameters
| Param                   | Where  | Optional | Type                   | Sample | Remark                    |
|-------------------------|--------|----------|------------------------|--------|---------------------------|
| token                   | header | no       | [access token](#token) |        | Permission:`triages_write` |
| id                      | params | no       | [text](#text)          |        |                           |
| chief_complains"        | body   | yes      | [text](#text)          |        |                           |
| diastolic"              | body   | yes      | [text](#text)          |        |                           |
| edited_in_consultation" | body   | yes      | [text](#text)          |        |                           |
| end_timestamp"          | body   | yes      | [text](#text)          |        |                           |
| head_circumference"     | body   | yes      | [text](#text)          |        |                           |
| heart_rate"             | body   | yes      | [text](#text)          |        |                           |
| height"                 | body   | yes      | [text](#text)          |        |                           |
| last_deworming_tablet"  | body   | yes      | [text](#text)          |        |                           |
| remark"                 | body   | yes      | [text](#text)          |        |                           |
| respiratory_rate"       | body   | yes      | [text](#text)          |        |                           |
| spo2"                   | body   | yes      | [text](#text)          |        |                           |
| start_timestamp"        | body   | yes      | [text](#text)          |        |                           |
| systolic"               | body   | yes      | [text](#text)          |        |                           |
| temperature"            | body   | yes      | [text](#text)          |        |                           |
| triage_id"              | body   | yes      | [text](#text)          |        |                           |
| user_id"                | body   | yes      | [text](#text)          |        |                           |
| visit_id"               | body   | yes      | [text](#text)          |        |                           |
| weight"                 | query  | yes      | [text](#text)          |        |                           |

##### Sample output
```json
{
    "chief_complains": null, 
    "diastolic": 123, 
    "edited_in_consultation": false, 
    "end_timestamp": "2016-04-11T10:18:54.255Z", 
    "head_circumference": null, 
    "heart_rate": null, 
    "height": null, 
    "last_deworming_tablet": null, 
    "remark": null, 
    "respiratory_rate": null, 
    "spo2": null, 
    "start_timestamp": "1994-04-07T21:09:31.481Z", 
    "systolic": 132, 
    "temperature": null, 
    "triage_id": "unl8QApPvoIydgGy", 
    "user_id": "9XfxvYX5Dfg6GC6t", 
    "visit_id": "VJBP5Zpt8GEs8Mci", 
    "weight": null
}
``` 

#### `DELETE /triages/:id`
##### Input parameters
| Param                | Where  | Optional | Type                   | Sample | Remark                                |
|----------------------|--------|----------|------------------------|--------|---------------------------------------|
| token                | header | no       | [access token](#token) |        | Permission:`triages_write` |
| id                   | params | no       | [text](#text)          |        |                                       |

##### Sample output
```json
{
    "chief_complains": null, 
    "diastolic": 123, 
    "edited_in_consultation": false, 
    "end_timestamp": "2016-04-11T10:18:54.255Z", 
    "head_circumference": null, 
    "heart_rate": null, 
    "height": null, 
    "last_deworming_tablet": null, 
    "remark": null, 
    "respiratory_rate": null, 
    "spo2": null, 
    "start_timestamp": "1994-04-07T21:09:31.481Z", 
    "systolic": 132, 
    "temperature": null, 
    "triage_id": "unl8QApPvoIydgGy", 
    "user_id": "9XfxvYX5Dfg6GC6t", 
    "visit_id": "VJBP5Zpt8GEs8Mci", 
    "weight": null
}
```

### `visits.js`
#### `GET /visits/`
##### Input parameters
| Param            | Where  | Optional | Type                   | Sample | Remark                   |
|------------------|--------|----------|------------------------|--------|--------------------------|
| token            | header | no       | [access token](#token) |        | Permission:`visits_read` |
| create_timestamp | query  | yes      | [timestamp](#timestamp)|        |                          |
| tag              | query  | yes      | [integer](#integer)    |        |                          |
| next_station     | query  | yes      | [integer](#integer)    |        |                          |
| patient_id       | query  | yes      | [text](#text)          |        |                          |
| offset           | query  | yes      | [integer](#integer)    |        |                          |
| sort_by          | query  | yes      | [integer](#integer)    |        |                          |
| limit            | query  | yes      | [integer](#integer)    |        |                          |

##### Sample output
```json
[
    {
        "create_timestamp": "2016-04-07T11:53:21.238Z", 
        "next_station": 2, 
        "patient_id": "MPa8EB156FESG3wH", 
        "tag": 5, 
        "visit_id": "XXwXvQsv24cwfSta"
    }, 
    {
        "create_timestamp": "2016-04-11T10:05:36.359Z", 
        "next_station": 1, 
        "patient_id": "ECygzeKPIz7NfXXk", 
        "tag": 1, 
        "visit_id": "yg4b8V6JBz4Bpyy2"
    }, 
    {
        "create_timestamp": "2016-04-11T11:09:36.994Z", 
        "next_station": 1, 
        "patient_id": "2P71lCpwLI6XqJMN", 
        "tag": 1, 
        "visit_id": "ZpqpFLFjxh7MHtA4"
    }
]

```

#### `POST /visits/`
##### Input parameters
| Param                | Where  | Optional | Type                   | Sample | Remark                                |
|----------------------|--------|----------|------------------------|--------|---------------------------------------|
| token                | header | no       | [access token](#token) |        | Permission:`visits_write` |
| tag              | body  | no       | [integer](#integer)    |        |                          |
| next_station     | body  | yes      | [integer](#integer)    |        |                          |
| patient_id       | body  | no      | [text](#text)          |        |                          |

##### Sample output
```json
{
    "create_timestamp": "2016-04-11T11:09:36.994Z", 
    "next_station": 1, 
    "patient_id": "2P71lCpwLI6XqJMN", 
    "tag": 1, 
    "visit_id": "ZpqpFLFjxh7MHtA4"
}
```

#### `PUT /visits/`
##### Input parameters
| Param                | Where  | Optional | Type                   | Sample | Remark                                |
|----------------------|--------|----------|------------------------|--------|---------------------------------------|
| token                | header | no       | [access token](#token) |        | Permission:`visits_write` |
| id                   | params | no       | [text](#text)          |        |                                       |
| tag              | body  | yes      | [integer](#integer)    |        |                          |
| next_station     | body  | yes      | [integer](#integer)    |        |                          |
| patient_id       | body  | yes     | [text](#text)          |        |                          |

##### Sample output
```json
{
    "create_timestamp": "2016-04-11T11:09:36.994Z", 
    "next_station": 1, 
    "patient_id": "2P71lCpwLI6XqJMN", 
    "tag": 1, 
    "visit_id": "ZpqpFLFjxh7MHtA4"
}
```

#### `DELETE /visits/:id`
##### Input parameters
| Param                | Where  | Optional | Type                   | Sample | Remark                                |
|----------------------|--------|----------|------------------------|--------|---------------------------------------|
| token                | header | no       | [access token](#token) |        | Permission:`visits_write` |
| id                   | params | no       | [text](#text)          |        |                                       |

##### Sample output
```json
{
    "create_timestamp": "2016-04-11T11:09:36.994Z", 
    "next_station": 1, 
    "patient_id": "2P71lCpwLI6XqJMN", 
    "tag": 1, 
    "visit_id": "ZpqpFLFjxh7MHtA4"
}
```



# Basic information

## How to access it

| Environment                                              | HTTP  | Host                  | Port |
|----------------------------------------------------------|-------|-----------------------|------|
| [Production@Heroku]()                                    | https | one2one.herokuapp.com | 443  |
| [Stage@Heroku]()                                         | https | ehr-121.herokuapp.com | 443  |
| [Demo/Development@Heroku](https://ehr-api.herokuapp.com) | https | ehr-api.herokuapp.com | 443  |
| [Local@WebStorm](http://localhost:3000)                  | http  | localhost             | 3000 |
| Raspberry Pi                                             | http  | 192.168.0.123         | 3000 |

## Useful tools

### Testing

#### Postman

- What is it?
- How to install it?
- How to use it?

#### JMeter
- What is it?
- How to install it?
- How to use it?

### Coding

#### JSHint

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
- 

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

### email
- Minimal length is 3
- Must contain "@" not as the first nor last character
- "." Must not be the first nor last character
- Must only consists of these characters
	- a-z
	- A-Z
	- 0-9
	<!-- - !#$%&'*+-/=?^_`{|}~ -->

### address

### phone

### text

### access_token
- Random string with length of 255
- [Implementation] (https://scotch.io/tutorials/authenticate-a-node-js-api-with-json-web-tokens)

### refresh_token
- Random string with length of 255

### station_integer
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
	| add/create/insert    |`add`   |`add_patient`  |
	| delete/remove/revoke |`delete`|`delete_token` |
	| read/get/see/check   |`get`   |`get_inventory`|
	| modify/update/edit   |`edit`  |`edit_any_user`|

### List of permissions

- `get_patient`
- `add_patient`
- `edit_patient`
- `delete_patient`
- `add_inventory`
- `get_inventory`
- `edit_inventory`
- `delete_inventory`
- `add_inventory_update`
- `get_inventory_update`
- `edit_inventory_update`
- `delete_inventory_update`
- `add_comment`
- `delete_any_comment`
- `edit_any_comment`
- `get_comment`
- `add_visit`
- `get_visit`
- `edit_visit`
- `delete_visit`
- `add_triage`
- `get_triage`
- `edit_triage`
- `delete_triage`
- `add_consultation`
- `get_consultation`
- `edit_consultation`
- `delete_consultation`
- `add_pharmacy`
- `get_pharmacy`
- `edit_pharmacy`
- `delete_pharmacy`
- `add_slum`
- `delete_slum`
- `edit_slum`
- `add_medication`
- `edit_medication`
- `get_medication`
- `delete_medication`
- `add_country`
- `edit_country`
- `delete_country`
- `get_token`
- `delete_token`
- `add_user`
- `edit_any_user`
- `delete_any_user`
- `add_relationship`
- `get_relationship`
- `edit_relationship`
- `delete_relationship`
- `add_role`
- `edit_role`
- `delete_role`
- `add_photo`
- `get_photo`
- `delete_photo`
- `add_diagnosis`
- `get_diagnosis`
- `edit_diagnosis`
- `delete_diagnosis`
- `add_receipt`
- `get_receipt`
- `edit_receipt`
- `delete_receipt`

## Detail
### `user.js`

#### {John} [Login] `GET /v1/user/`
- Request

	|Param   |Optional|Type                 |Sample                           |Remark|
	|--------|--------|---------------------|---------------------------------|------|
	|email   |no      |[email](#email)      |`email:louis@email.com`          |      |
	|password|no      |[password](#password)|`password:asdfwecqpomasl12r2`    |      |
	|slum_id |?       |integer              |`slum_id:14214`                  |      |
	|time    |no      |time                 |                                 |Set time for server app|

- Response

	|Param  |Optional|Type                         |Sample                   |Remark|
	|-------|--------|-----------------------------|-------------------------|------|
	|email  |no      |[email](#email)              |`email":"louis@email.com`|      |
	|slum_id|?       |integer                      |`slum_id:14214`          |      |
	|token  |no      |[access token](#access_token)|?                        |      |

- Logic
	1. Basic-Auth decoder into email and password
	2. Search if email exists
	3. if exist, combine password with salt and then hash with SHA-256 into processed password
	4. Compare processed password with `processed_password` in database
	5. if matched, generate token and store it in `token` table
	6. response with token + user info (see "Response")
- Sample
	- Request
	- Response

#### [Renew access token] `GET /v1/user/`
- Request

	|Param        |Optional|Type                           |Sample                           |Remark|
	|-------------|--------|-------------------------------|---------------------------------|------|
	|refresh_token|no      |[refresh token](#refresh_token)|                                 |      |
	|device_id    |no      |[device id](#device_id)        |                                 |      |
	|token        |no      |[access token](#access_token)  |                                 |      |

- Response
- Logic
- Sample

- [Sign up] `POST /v1/user/`
	- Request

		| Param            | Optional | Type                          | Sample | Remark                    |
		|------------------|----------|-------------------------------|--------|---------------------------|
		| token            | no       | [access token](#access_token) |        | Permission:`add_user` |
		| email            | no       | email                         |        |                           |
		| password         | no       | password                      |        |                           |
		| first_name       | no       | [text](#text)                 |        |                           |
		| gender           | yes      | text                          |        |                           |
		| honorific        | yes      | text                          |        |                           |
		| middle_name      | yes      | text                          |        |                           |
		| last_name        | yes      | text                          |        |                           |
		| phone_country_id | yes      |                               |        |                           |
		| phone_number     | yes      |                               |        |                           |
		| birthday         | yes      |                               |        |                           |
		| create_id        | yes      |                               |        |                           |

#### `{TODO copy requests from POST}` [Update user info] `PUT /v1/user/`
- Request

	|Param   |Optional|Type                         |Sample                           |Remark|
	|--------|--------|-----------------------------|---------------------------------|------|
	|token   |no      |[access token](#access_token)|                                 |Permission: ``|
	|email   |yes     |email                        |`"email":"louis@email.com"`      |      |
	|password|yes     |password                     |`"password":"asdfwecqpomasl12r2"`|      |
	|name    |no      |[text](#text)                |                                 |      |

- Response

	|Param|Optional|Type|Sample|Remark|
	|---|---|---|---|---|

#### `{TODO copy requests from POST}` [Search user] `GET /v1/user/search/`
- Request

	|Param        |Optional|Type           |Sample|Remark|
	|-------------|--------|---------------|------|------|
	|first_name   |yes     |string         |      |      |
	|middle_name  |yes     |string         |      |      |
	|last_name    |yes     |string         |      |      |
	|gender       |yes     |string         |      |      |
	|email        |yes     |[email](#email)|      |      |

	|Header|Sample|Remark|
	|---|---|---|

- Response

	|Param|Optional|Type|Sample|Remark|
	|---|---|---|---|---|

#### [Forget password] `GET /v1/users/forget_password`
- Request

	|Param        |Optional|Type                         |Sample|Remark|
	|-------------|--------|-----------------------------|------|------|
	|token        |no      |[access token](#access_token)|      |      |

- Response

- Sample


#### [Logout] `DELETE /v1/users/logout`
- Request

	|Param        |Optional|Type                         |Sample|Remark|
	|-------------|--------|-----------------------------|------|------|
	|token        |no      |[access token](#access_token)|      |      |
	|device_id    |no      |[device id](#device_id)      |      |      |

- Response
- Sample

#### [Get list of tokens] `GET /v1/users/token`
- Request
	
	|Param        |Optional|Type                         |Sample|Remark|
	|-------------|--------|-----------------------------|------|------|
	|token        |no      |[access token](#access_token)|      |Permission: `get_token`|
	|user_id      |yes     |                             |      |      |
	
#### [Revoke token] `DELETE /v1/users/token`
- Request

	|Param        |Optional|Type                         |Sample|Remark|
	|-------------|--------|-----------------------------|------|------|
	|token        |no      |[access token](#access_token)|      |      |

- Sample

#### [Block device] `POST /v1/users/block_device`
- Request

	|Param        |Optional|Type                   |Sample|Remark            |
	|-------------|--------|-----------------------|------|------------------|
	|device_id    |no      |[device id](#device_id)|      |                  |
	|token        |no      |                       |      |current user token|

- Sample

#### [Revoke device blockage] `DELETE /v1/users/block_device`
- Request

	|Param        |Optional|Type          |Sample|Remark|
	|-------------|--------|--------------|------|------|

- Sample response

#### [Get list of roles] `GET /v1/users/role/`

- Request

	| Param               | Optional | Type         | Sample | Remark |
	|---------------------|----------|--------------|--------|--------|
	| token               | no       | access token |        |Permission: none|
	| name                | yes      | text         |        |        |
	| read_patient_record | yes      | boolean      |        |        |
	| add_to_inventory    | yes      | boolean      |        |        |
	| add_slum            | yes      | boolean      |        |        |
	| add_comment         | yes      | boolean      |        |        |
	| revoke_any_token    | yes      | boolean      |        |        |
	| read_inventory      | yes      | boolean      |        |        |
	| reset_any_password  | yes      | boolean      |        |        |
	| add_patient         | yes      | boolean      |        |        |
	| delete_patient      | yes      | boolean      |        |        |
	| add_visit           | yes      | boolean      |        |        |
	| add_triage          | yes      | boolean      |        |        |
	| add_consultation    | yes      | boolean      |        |        |
	| add_pharmacy        | yes      | boolean      |        |        |
	| add_medication      | yes      | boolean      |        |        |
	| delete_medication   | yes      | boolean      |        |        |

#### [Get a role by id] `GET /v1/users/role/:id`
#### [Update a role by id] `PUT /v1/users/role/:id`
#### [Add a new role] `POST /v1/users/role/`

---

### `patient.js`

#### [Get list of patients] `GET /v1/patients/`
- Request

	| Param            | Optional | Type                                | Sample                 | Remark                    |
	|------------------|----------|-------------------------------------|------------------------|---------------------------|
	| token            | no       | [access token](#access_token)       | `token=?`              | Permission: `get_patient` |
	| next_station     | yes      | [station integer](#station_integer) | `next_station=1`       |                           |
	| age              | yes      | integer                             | `age=18`               |                           |
	| age_ot           | yes      | integer                             | `age_ot=18`            | ot = older then           |
	| age_yt           | yes      | integer                             | `age_yt=18`            | yt = younger then         |
	| slum_id          | yes      | integer                             | `slum_id=2`            |                           |
	| gender           | yes      | text                                | `gender=male`          |                           |
	| blood_type       | yes      | text                                | `blood_type=o`         |                           |
	| country_id       | yes      | integer                             | `country_id=1`         |                           |
	| email            | yes      | [email](#email)                     | `email=louis@mail.com` |                           |
	| related_to_id    | yes      | integer                             | `related_to_id=1`      |                           |
	| phone_country_id | yes      | integer                             | `phone_country_id=1`   |                           |
	| phone_number     | yes      | text                                | `phone_number=1`       |                           |
	| limit            | yes      | integer                             | `limit=30`             | default value is 500      |
	| offset           | yes      | integer                             | `offset=30`            | default value is 0        |
	| sort_by          |          |                                     |                        |                           |

- Sample response

	```json
	[
		{
		"patient_id": "1",
		"honorific": null,
		"first_name": "Adam",
		"middle_name": null,
		"last_name": "Levine",
		"phone_country_id": "855",
		"phone_number": "1234567890",
		"address": "asfasdfadsfasdasdf",
		"date_of_birth": null,
		"gender": "male",
		"photo": null,
		"slum_id": "1",
		"blood_type": null,
		"create_timestamp": "2015-11-23T16:04:12.704Z",
		"last_seen": "2015-11-23T16:04:12.704Z"
		},
		{
		"patient_id": "2",
		"honorific": null,
		"first_name": "Madam",
		"middle_name": null,
		"last_name": "Levine",
		"phone_country_id": "855",
		"phone_number": "987654321",
		"address": "asfasdfadsfasdasdf",
		"date_of_birth": null,
		"gender": "female",
		"photo": null,
		"slum_id": "1",
		"blood_type": null,
		"create_timestamp": "2015-11-23T16:04:53.725Z",
		"last_seen": "2015-11-23T16:04:53.725Z"
		},
		{
		"patient_id": "3",
		"honorific": null,
		"first_name": "Random",
		"middle_name": null,
		"last_name": "Levine",
		"phone_country_id": "855",
		"phone_number": "7301849635",
		"address": "asfasdfadsfasdasdf",
		"date_of_birth": null,
		"gender": "agender",
		"photo": null,
		"slum_id": "1",
		"blood_type": null,
		"create_timestamp": "2015-11-23T16:06:46.026Z",
		"last_seen": "2015-11-23T16:06:46.026Z"
		}
	]
	```
#### [Get patient by id] `GET /v1/patients/:id`
- Request
	`TODO copy from GET /v1/patients/`
- Response
- Sample

#### [Add new patient] `POST /v1/patients/`
- Request
	`TODO copy from GET /v1/patients/ + Permission: add_patient`
- Response
- Sample

#### [Update patient info] `PUT /v1/patients/:id`
- Request

	|Param        |Optional|Type                         |Sample|Remark|
	|-------------|--------|-----------------------------|------|------|
	|token        |no      |[access token](#access_token)|      |Permission: `edit_patient`|
	|name         |yes     |[text](#text)                |      |      |
	|email        |yes     |[email](#email)              |      |      |
	|phone        |yes     |[phone](#phone)              |      |      |
	|birthday     |yes     |[birthday](birthday)         |      |      |

- Response
- Sample

#### [Delete patient by id] `DELETE /v1/patients/:id`

---

### `visit.js`

#### [Add new visit] `POST /v1/visit/`
- Request

	|Param        |Optional|Type                         |Sample|Remark|
	|-------------|--------|-----------------------------|------|------|
	|token        |no      |[access token](#access_token)|      |Permission: `add_visit`|
	|patient_id   |        |                             |      |      |
	|date         |        |                             |      |      |

- Sample response

#### [Add new triage record] `POST /v1/visit/triage/:visit_id`
- Logic
    Add visit first, then attach the visit id to this API, and the backend will automatically attach the 2 together
- Request

	|Param                   |Optional|Type                         |Sample|Remark                             |
	|------------------------|--------|-----------------------------|------|-----------------------------------|
	|token                   |no      |[access token](#access_token)|      |Permission: `add_triage`, `edit_visit`|
	|user_id                 |no      |integer                      |      |                                   |
	|time                    |no      |time                         |      |                                   |
	|visit_id                |no      |integer                      |      |                                   |
	|start_time              |no      |timestamp                    |      |                                   |
	|end_time                |no      |timestamp                    |      |                                   |
	|distolic                |yes     |integer                      |      |                                   |
	|systolic                |yes     |integer                      |      |                                   |
	|heart_rate              |yes     |integer                      |      |                                   |
	|weight                  |yes     |integer                      |      |                                   |
	|height                  |yes     |integer                      |      |                                   |
	|temperature_celsius     |yes     |integer                      |      |                                   |
	|spo2                    |yes     |integer                      |      |                                   |
	|martial_status          |yes     |integer                      |      |                                   |
	|respiratory_rate        |yes     |integer                      |      |                                   |
	|last_deworming_date     |yes     |date                         |      |                                   |
	|currently_pregnant      |yes     |integer                      |      |carrying how many babies (0 .. inf)|
	|currently_breast_feeding|yes     |boolean                      |      |                                   |
	|amount_of_child         |yes     |integer                      |      |                                   |
	|amount_of_miscarrage    |yes     |integer                      |      |                                   |
	|amount_of_aboration     |yes     |integer                      |      |                                   |
	|last_menstural_period   |yes     |timestamp                    |      |                                   |

- Sample response

#### [Add new consultation record] `POST /v1/visit/consulatation/:visit_id`
- Request

	|Param        |Optional|Type                         |Sample|Remark|
	|-------------|--------|-----------------------------|------|------|
	|token        |no      |[access token](#access_token)|      |Permission: `add_consultation`, `edit_visit`|
	|user_id      |no      |                             |      |      |
	|time         |no      |                             |      |      |
	|visit_id     |no      |                             |      |      |
	|start_time   |no      |                             |      |      |
	|end_time     |no      |                             |      |      |


- Response
- Sample
#### [Add new pharmacy record] `POST /v1/visit/pharmacy/:visit_id`
- Request

	|Param        |Optional|Type                         |Sample|Remark|
	|-------------|--------|-----------------------------|------|------|
	|token        |no      |[access token](#access_token)|      |Permission: `add_pharmacy`, `edit_visit`|
	|user_id      |no      |                             |      |      |
	|time         |no      |                             |      |      |
	|visit_id     |no      |                             |      |      |
	|start_time   |no      |                             |      |      |
	|end_time     |no      |                             |      |      |

- Response
- Sample

---

### `inventory.js`

#### [Get list of inventory items] `GET /v1/inventory/`
- Request

	|Param           |Optional|Type                         |Sample|Remark|
	|----------------|--------|-----------------------------|------|------|
	|token           |no      |[access token](#access_token)|      |Permission: `get_inventory`|
	|limit           |        |                             |      |      |
	|offset          |        |                             |      |      |
	|any_receipt_id  |        |                             |      |      |
	|name            |        |                             |      |      |
	|any_expiry_date |        |                             |      |      |
	|any_batch_number|        |                             |      |      |
	|medication_id   |        |                             |      |      |
	|sort_by         |        |                             |      |      |

- Response
- Sample
#### [Get information about a specific item] `GET /v1/inventory/:id`
- Request
- Response
- Sample

#### [Add an inventory update] `POST /v1/inventory/`
- Request

	|Param        |Optional|Type                         |Sample|Remark|
	|-------------|--------|-----------------------------|------|------|
	|token        |no      |                             |      |Permission: `add_inventory`|
	|remark       |yes     |                             |      |      |
	|user_id      |        |                             |      |      |
	|new_value    |        |                             |      |      |

- Response
- Sample

#### [Create new inventory item] `PUT /v1/inventory/`
- Request

	| Param          | Optional | Type         | Sample | Remark         |
	|----------------|----------|--------------|--------|----------------|
	| token          | no       | access token |        | Permission: `modify_` |
	| name           |          |              |        |                |
	| batch_number   |          |              |        |                |
	| barcode_number |          |              |        |                |
	|                |          |              |        |                |
	|                |          |              |        |                |
	|                |          |              |        |                |

- Response
- Sample

#### [Delete an inventory item] `DELETE /v1/inventory/:id`
- Request
- Response
- Sample

---

### `diagnosis.js`

#### [Get list of diagnosis] `GET /v1/diagnosis/`
- Request

	|Param            |Optional|Type                         |Sample|Remark        |
	|-----------------|--------|-----------------------------|------|--------------|
	|token            |no      |[access token](#access_token)|      |Permission: ``|
	|chief_complain_id|yes     |integer                      |      |              |
	|medication_id    |yes     |integer                      |      |              |
	|name             |yes     |text                         |      |              |
	|sort_by          |yes     |                             |      |              |
	
- Sample response
	
	```json
	[
		{
			"diagnosis_id": "asdfadwfasdf",
			"webbed_url": null,
			"name": "sadasdvwqvw",
			"symptoms": null,
			"description": null
		},
		{
			"diagnosis_id": "sdfadwad",
			"webbed_url": null,
			"name": "sdfasdfadsf",
			"symptoms": null,
			"description": null
		}
	]
	```

 #### [Get a diagnosis by id] `GET /v1/diagnosis/:id`
 #### [Add a diagnosis] `POST /v1/diagnosis/`
 #### [Edit a diagnosis by id] `PUT /v1/diagnosis/:id`
 #### [Delete a diagnosis by id] `DELETE /v1/diagnosis/:id`

---

### `chief_complain.js`

#### {DONE - Louis} [Get list of chief complains] `GET /v1/chief_complain/`
- Request

	|Param        |Optional|Type                |Sample|Remark|
	|-------------|--------|--------------------|------|------|
	|token        |        |                    |      |Permission: ``|
	|diagnosis_id |        |                    |      |      |
	|name         |        |                    |      |      |
	|sort_by      |        |                    |      |      |
- Sample response

	```json
	[
		{
		"chief_complain_id": "1",
		"name": "testing"
		},
		{
		"chief_complain_id": "2",
		"name": "testing2"
		},
		{
		"chief_complain_id": "3",
		"name": "testing3"
		}
	]
	```

#### {DONE - Louis} [Get a chief complain by id] `GET /v1/chief_complain/:id`
#### {DONE - Louis} [Update a chief complain by id] `PUT /v1/chief_complain/:id`
#### {DONE - Louis} [Add a chief complain] `POST /v1/chief_complain/`
#### {DONE - Louis} [Delete a chief complain by id] `DELETE /v1/chief_complain/`

---

### `medication.js`

#### [Get list of medications] `GET /v1/medication/`
- Request

	|Param        |Optional|Type                         |Sample|Remark|
	|-------------|--------|-----------------------------|------|------|
	|token        |no      |[access token](#access_token)|      |Permission: ``|
	|diagnosis_id |yes     |text                         |      |      |
	|name         |yes     |text                         |      |      |
	|form         |yes     |[form](#form)                |      |      |
	|dosage       |yes     |integer                      |      |      |
	|concentration|yes     |integer                      |      |      |
	|sort_by      |yes     |[Sort-by text](#sort_by_text)|      |      |
	|offset       |yes     |                             |      |      |
	|limit        |yes     |                             |      |      |
	

#### [Get a medication] `GET /v1/medication/:id`	- Request
#### [Update a medication by id]
#### [Add a medication]
#### [Delete a medication]

---

### `location.js`

#### [Get list of slums] `GET /v1/location/slum/`
- Request

	|Param        |Optional|Type                         |Sample|Remark                                      |
	|-------------|--------|-----------------------------|------|--------------------------------------------|
	|token        |no      |[access token](#access_token)|      |if no token, only returns list of slum names <br> Permission: ``|
	|name         |yes     |text                         |      |search in both english and native name      |
	|english_name |yes     |text                         |      |                                            |
	|native_name  |yes     |text                         |      |                                            |
	|location_near|yes     |geo                          |      |Override `sort_by`                          |
	|country_id   |yes     |text                         |      |                                            |
	|sort_by      |yes     |[Sort-by text](#sort_by_text)|      |                                            |
	| limit ||||||
	| offset ||||||

- Response
	- Default sort by `slum_id`

#### [Get a slum] `GET /v1/location/slum/:id`
- Request

	|Param        |Optional|Type                         |Sample|Remark|
	|-------------|--------|-----------------------------|------|------|
	|token        |no      |[access token](#access_token)|      |Permission: ``|

#### [Add a slum] `POST /v1/location/slum/`
#### [Update a slum by id] `PUT /v1/location/slum/:id`
#### [Delete a slum by id] `DELETE /v1/location/slum/:id`
#### [Get list of countries] `GET /v1/location/country/`
- Request

	|Param              |Optional|Type                         |Sample|Remark|
	|-------------------|--------|-----------------------------|------|------|
	|token              |no      |[access token](#access_token)|      |Permission: ``|
	|english_name       |yes     |                             |      |      |
	|native_name        |yes     |                             |      |      |
	|name               |yes     |                             |      |      |
	|phone_country_code |yes     |                             |      |      |
	|phont_number_format|yes     |                             |      |      |
	|default_timezone   |no      |timezone_string              |      |      |
	|sort_by            |yes     |                             |      |      |

#### [Get a country] `GET /v1/location/country/:id`
- Request

	|Param        |Optional|Type                         |Sample|Remark|
	|-------------|--------|-----------------------------|------|------|
	|token        |no      |[access token](#access_token)|      |Permission: ``|

---

### `statistic.js`

`TODO: figure out what kind of statistic they actually want`

---

### `static.js`

#### [Download apk] `GET /v1/static/apk/`
- Request
	- None
- Response
	- The apk file (if exist)
#### [Check if static data needs to be updated] GET /v1/static/update/
- Request

	|Param        |Optional|Type                |Sample|Remark|
	|-------------|--------|--------------------|------|------|
	|table_id|No|?|||

- Response
	- `0`
		- front end need to update that table
	- `1`
		- front end DON'T need to update that table
- Sample
	- `https://ehr-testing.heroku.com/v1/static/update?table_id=1&last_update=1445403911769`

#### [System status] `GET /static/status/`
- Request
	- no params
- Sample response
	
	```json
	{
		"app": "0.4.0",
		"node": "4.1.0",
		"npm": "3.3.12",
		"port": 3000,
		"query_count": 0,
		"running_for": {
			"year": 0,
			"week": 0,
			"day": 0,
			"hour": 0,
			"minute": 0,
			"second": 3,
			"millisecond": 15
		}
	}
	```

#### [Get timezones list] `GET /static/timezones`  

- Request
	- None
- Sample response
	```json
	[
	  {
	    "id": "Africa/Abidjan",
	    "name": "Abidjan",
	    "offset": 0
	  },
	  {
	    "id": "Asia/Hong_Kong",
	    "name": "Hong Kong",
	    "offset": -480
	  },
	  {
	    "id": "Zulu",
	    "name": "Zulu",
	    "offset": 0
	  }
	]
	```
#### [Shutdown system] `DELETE /static/system/`
- Request
	- token with permission
- Response
	- no response (dah)